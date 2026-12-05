# Playbooks — Meta-Analysis Framework & Index

Read this file **before** loading any specific playbook. It defines the execution protocol shared by all playbooks: how to classify a request, how to manage context, when to load league-specific data, and how to narrate the work. Individual playbooks focus on task-specific data loads, analysis patterns, and pitfalls — they do not repeat this framework.

---

## 1. Cursory vs detailed — the gate

Before loading any data, classify the request:

**Cursory** — proceed immediately, no playbook needed:
- Uses only: training data, already-cached character files (`meta.json`, `inventory.json`, `journal.md`), a single pobb.in/poedb.tw XML diff, or a ninja price lookup
- Expected new tokens: <5K; no heavy data fetches; no wiki pages, transcripts, or tree node lookups
- Examples: "what does this item do?", quick price check, which mastery should I pick?

**Detailed** — load this file + matching specific playbook, then wait for user approval before pulling data:
- Will touch: passive tree node descriptions, wiki pages, YouTube transcripts, multiple builds, or multiple data sources in sequence
- Involves: multiple distinct analysis stages, or >10K expected new tokens
- Trigger phrases: "comprehensive analysis", "optimize my build", "compare these guides", "full review", or any request where you can enumerate 4+ distinct data sources needed

When a request is **detailed**, respond before touching any data:
> "This looks like a detailed analysis. Here's what I'd cover and in what order: [stage list with expected data sources]. Want me to proceed, or should we narrow the scope first?"

Only load data once the user confirms. This prevents spending 20K tokens on an analysis the user wanted as a 2-sentence summary.

**Design vs analysis mode (build-related detailed tasks only):** alongside the effort gate, establish which *mode* the session is in before loading data. **Design mode** — the build doesn't exist yet, or is being fundamentally rethought: use [`build-design.md`](build-design.md), which produces the build profile. **Analysis mode** — improving a character that already exists in-game: use the analysis playbooks (gear-shopping, tree-analysis, dps-analysis, build-optimization-sim), which consume the build profile (§2d). The build profile is the handoff artifact between the two modes. Full rationale, sub-modes, and the knowledge taxonomy behind this split: [`PLANNING.md`](PLANNING.md) §2 and §5.

---

## 2. Pre-flight protocol (every detailed task)

Run these before loading task-specific data. Individual playbooks list the tools to call; this section explains when and why.

### 2a — Context headroom
Call `mcp__pob__get_context_usage` before loading heavy data. The tool reads the last 8KB of the session JSONL — it's fast.

| Usage | Action |
|---|---|
| < 60% | Proceed normally |
| 60–79% | Prefer cached summaries; use compact tool outputs (category-specific stats, not `category='all'`); skip transcripts unless essential |
| 80%+ | Write key findings to `character_data/` before continuing; ask the user to `/compact` before the next heavy stage |

Rough token costs (calibrated from real sessions — see `character_data/analysis_log.md`):

| Source | Approx tokens |
|---|---|
| `meta.json` | ~500 |
| `inventory.json` | ~2–3K |
| `build.md` + `journal.md` (rolled) combined | ~5–7K — journals keep a Summary + last ~5 entries; full history in `journal-archive.md` (load only when needed) |
| YouTube transcript (38K chars) | ~10–12K |
| `reference_data/leagues/{league}.md` | ~4–5K |
| `lua_get_stats` result | ~500–1K |
| `get_tree_node` single-node lookup | ~300–500 tokens — **prefer this over Python BFS** for single-node "what does this give me?" questions |
| `find_jewel_affected_nodes` (full build scan) | ~1–2K — call before assuming any tooltip discrepancy is stale data |
| `list_cluster_jewel_nodes` | ~1–2K — fast structured view of all socketed clusters |
| `evaluate_threshold_jewels` | ~500 tokens — empty result for builds without threshold jewels |
| Python-processed output (tree diff, XML parse) | **only the output** — key efficiency win for bulk topology analysis |

For analyses that won't fit in one session, use the staged checkpoint pattern from [`multi-stage-analysis.md`](multi-stage-analysis.md).

After any multi-stage or context-heavy analysis, append an entry to `character_data/analysis_log.md` with actual vs. estimated token costs. That log is how the table above gets calibrated.

### 2b — League reference
Load `reference_data/leagues/{current-league}.md` at the start of any session involving current-league content. Per-league summaries cover drop tables, unique items, scarab/atlas-node availability, and strategic implications — things that change every 3 months and aren't in Claude's training. The current league name is set in `.mcp.json` as `POE_LEAGUE`.

If the file doesn't exist for the current league, generate it via a sub-agent (see section 6) so the raw wiki page never enters main context. The agent fetches `https://www.poewiki.net/wiki/{LeagueName}_league`, summarizes, writes the cache file, and returns only a brief confirmation. For per-mechanic deep dives during the same session, additional sub-agents per mechanic also work well.

### 2c — Character snapshot
If the task involves a specific character, read `character_data/{Account}/{League}/{Character}/meta.json` and `journal.md` before loading any live data. The journal records hard-won decisions (crafting results, build pivots, known pitfalls) that directly affect what to recommend — skipping it leads to re-solving problems already solved.

**Establish the character's mechanic context here** — its **league/realm** (the `{League}` in the path is the anchor) and whether it's an **event character** (e.g. a fresh-start event like Return of the Ancestors). This context drives the **scope filter** in §2e: only mechanics whose scope includes this context may be applied to the character. Capturing it now prevents recommending a mechanic the character can't actually use.

### 2d — Build profile and constraint margins (character analysis sessions)

For any session making recommendations about items, passive nodes, or gems for a specific character, run this after the character snapshot (§2c):

1. Read `character_data/{Account}/{League}/{Character}/build-profile.md`. If it doesn't exist, create a minimal one from the current PoB state before continuing (format spec: [`build-profile-format.md`](build-profile-format.md)).
2. Compute constraint margins: call `mcp__pob__compute_constraint_margins(profile_path, write_back=true)` — it fills the Current/Margin columns in Section 6 from live stats and flags violated/near-floor constraints. Rows it marks "manual" (non-numeric thresholds like leech-source-present) still need eyeballing. (Manual fallback if the tool is unavailable: `lua_get_stats(category='all')` and fill the columns by hand.) `mcp__pob__sync_character_cache` similarly refreshes `meta.json`/`inventory.json` from the loaded build at pre-flight — prefer it over hand-editing those files.

**Why this is the foundation for character analysis:** Sections 3 (Stat Priority) and 4 (Mod Value Overrides) serve as both the *scoring function* (what "better" means for this build) and the *constraint reduction mechanism* (collapsing a 30-40 mod pool to the 6-10 candidates that actually matter). Without the profile, recommendations fall back to generic tier evaluation — which is wrong for any build with non-standard scaling (conversion, leech mechanics, forced-crit engines, etc.). With it, even exhaustive optimization over a single slot or item is tractable.

Applies to: gear-shopping (required), tree-analysis (required), dps-analysis (required), build-optimization-sim (required). build-comparison uses it conditionally — when one of the builds is the current character.

### 2e — Freshness index (model-aware)
Consult [`reference_data/freshness_index.md`](../reference_data/freshness_index.md) when a stage's input is
patch-specific mechanic/item/system knowledge. Look up the **running model's** training cutoff there and
treat anything newer than that cutoff as must-verify rather than answer-from-memory (the generic "training
is old" warning becomes a precise per-model boundary — the index's cutoff table has the current numbers, and
its "current league" callout says how far past every cutoff the game has moved).
This bites at specific stages — asserting how a mechanic works, evaluating a unique/node's *current* stats —
not every step, but checking once at pre-flight primes you to catch those moments. The `freshness-check`
skill auto-surfaces it.

**Scope filter (compartmentalization).** The freshness index is patch-keyed; its mechanic-keyed companion
[`reference_data/mechanics_index.md`](../reference_data/mechanics_index.md) tags each mechanic's current
**scope** (`core` / `challenge-league` / `event-only` / `removed` / `disabled-this-league` / `nerfed`). Using
the character's context from §2c, **only consider mechanics whose scope includes that context**: a
`challenge-league` mechanic (e.g. Mirage Djinn coins) is not present for a Standard or next-league character;
an `event-only` mechanic (e.g. Return of the Ancestors Forbidden Tattoos) is not present for a normal league
character; a `removed` / `disabled-this-league` one is not present at all right now. This keeps league/event
data from bleeding into the wrong build. (For a non-character analysis, the "context" is whichever league/realm
the question is about.)

---

## 3. Narration norms

When starting a recognized task: *"Using the [X] playbook — quick triage first, then I'll pull [data sources]."*

Throughout the session:
- **Before fetching live data:** state the source and why ("Pulling current Eldritch pool from poewiki — the cached version is stale")
- **When caching new data:** say so ("Writing this to `reference_data/X.md` so future sessions don't re-fetch")
- **When data is stale, missing, or suspect:** ask the user. Their in-game observations are always more current than any cache or wiki. Frame it as force multiplication: "Up-to-date local data lets me run faster, more accurate analyses next time."
- **When sources conflict:** name which source you're trusting and why

### 3a — Offering choices, and the player's saved preferences

The player knows things no tool does: their budget, their alts, how they like to trade. When a request leaves
a choice open, bring them in instead of guessing.

1. **The request names its choice → just run it.** "scan temp prices" starts the scan.
2. **A choice is left open → check the player's saved preferences first.** A saved answer settles it; mention
   it in one line ("Using your saved scan tab, Temp").
3. **No saved answer:**
   - If a wrong guess would cost the player time or currency, **offer the options as a short numbered list**
     and wait. "scan temp" lists the scan modes.
   - If there is an obvious default that's cheap to undo, use it and say so in one line. Don't turn every
     task into a questionnaire.
4. **"Always do X" / "remember that" → save it** to the preferences file, and say where it was saved.
   "Show my preferences" lists them; "change my X" reopens the question.

Each playbook lists its own open choices; this section is the rule for handling them.

**The preferences file** is `character_data/<Account>/preferences.json`. `character_data/` is gitignored and lives
in the player's own `%APPDATA%`, so preferences are private to that player and survive suite updates. A missing
file or key just means "no saved answer". Claude creates and edits the file when the player answers; players
never need to edit it by hand.

| Key | Holds | Example |
|---|---|---|
| `ask` | How often to ask: `"always"`, `"when_costly"` (default), `"never"` (use defaults, say which) | `"when_costly"` |
| `answers` | Saved answers to open choices, by name | `{"include_minion_mods": true}` |
| `stash` | Scan tabs, their nicknames, the default tab and mode, whether to copy results to clipboard history (see [`stash-scanning.md`](stash-scanning.md)) | `{"scan_tabs": [{"name": "Temp", "aliases": ["temp"]}], "default_tab": "Temp"}` |
| `faustus` | The player's own Faustus listing settings (see [`stash-scanning.md`](stash-scanning.md)) | — |

Keep one player's values out of every other player's defaults: a setting that suits one player's routine is an
example, never a built-in default.

**Free-form personal instructions** ("I'm new to PoE, explain terms") belong in a `CLAUDE.local.md` at the
repo root. Claude Code reads it every session, and `.gitignore` keeps it out of commits.

---

## 4. Model selection

`mcp__pob__get_context_usage` reports the active model ID alongside session state.

Route by capability tier, not model ID (specific IDs drift as models are released and retired):

| Tier | Best for |
|---|---|
| Opus-class and above | Complex multi-step reasoning, novel build synthesis, difficult cross-analysis |
| Sonnet-class | General analysis, code, most PoE tasks — good default |
| Haiku-class | Fast lookups, price checks, simple queries |

Per-model **PoE training cutoffs** live in one place: the cutoff table in
[`reference_data/freshness_index.md`](../reference_data/freshness_index.md). Don't restate cutoff facts here
or in playbooks — look them up there. A model not listed in that table gets conservative freshness treatment
regardless of its capability tier (see the rule under that table).

If on Sonnet/Haiku and the task clearly needs deeper reasoning (synthesizing 5+ guide builds into a novel build), mention: *"This would benefit from Opus — you can switch with `/model opus` if you'd like."* Don't switch automatically. Log the model in `analysis_log.md` entries so patterns emerge over time.

---

## 5. Trust hierarchy

When sources conflict:
1. Live in-game observation by the user (item pastes, character API data)
2. GGG official exports (`reference_data/skilltree/`, `reference_data/atlastree/`)
3. GGG official patch notes / news posts (via [`reference_data/patch_notes_index.md`](../reference_data/patch_notes_index.md)) — authoritative for *what changed*; the wiki transcribes them with a lag of days-to-weeks, worst exactly when it matters (early league)
4. Live PoB TCP for the loaded build
5. Live wiki fetch via `mcp__poe-data-mcp__fetch_wiki_page`
6. Cached `reference_data/` — check the `fetched:`/`patch:` frontmatter before trusting
7. PoB's bundled tree data
8. Claude's training (last resort — often outdated on prices, mod availability, league mechanics)

For **prices/economy** specifically, this list doesn't apply: poe.ninja and the trade API are the only
acceptable sources; training data is never usable for prices at any confidence.

**"Live PoB TCP" means a consistent loadout, not merely a loaded file.** PoB derives loadouts from
matching titles across the tree spec, item set, skill set and config set. A mixed selection still
renders a full, plausible stat block (a real case: Chaos −52 alongside 75/75/75 elemental resists).
On any build with more than one set in a family, call `list_loadouts` before trusting a PoB number and
switch with `select_loadout` (it refuses incomplete loadouts unless `allowPartial` is passed). See
[`ISSUES.md`](../ISSUES.md) → "Resolved — PoB loadouts".

---

## 6. Sub-agents

When a task can be decomposed into bounded, independent queries, prefer spawning sub-agents over running them in main context. Each sub-agent runs in its own context window — raw inputs and intermediate work never enter mine. I only see the final summary the agent returns.

**Sub-agents earn their cost when:**
- Input or output would be >5K tokens (raw transcripts, wiki pages, full build XMLs)
- Multiple independent queries can run in parallel
- The scope is self-contained: the agent has everything it needs in its prompt

**Sub-agents are wasted when:**
- The lookup is a single tool call (price check, fetch one wiki page for a single fact)
- The work requires back-and-forth iteration (live build tuning, interactive simulation, tree-delta cycles)
- The synthesis can't happen without seeing the raw data (rare — usually the agent can extract enough)

**Decision rule:** if I'd be loading >5K tokens of raw content to extract <1K tokens of insight, delegate. The sub-agent reads the raw; I receive the digest.

**Common patterns (specifics live in the relevant playbooks):**
- One sub-agent per build for `build-comparison.md` (parses XML, returns structured digest)
- One sub-agent per guide for multi-guide synthesis (reads transcript, returns build extraction)
- One sub-agent for league reference cache generation (fetches wiki, writes cache file)

When spawning multiple sub-agents whose queries don't depend on each other, dispatch them in **a single message with parallel tool calls** rather than sequentially. This is the right pattern when (for example) you want to fetch and digest three guides simultaneously — total wall time is one agent's runtime, not three.

**Harness notes** (behaviors of the current Claude Code harness that playbook flows should account for):
- Agents launched via the Agent tool run **in the background by default**. When a stage gates on the digest (the next step needs the result), either launch synchronously (`run_in_background: false`) or end the turn and wait for the completion notification — don't redo the agent's work in main context while it runs.
- For read-only digestion (transcripts, wiki pages, build XMLs), prefer the **Explore** agent type over general-purpose — it's purpose-built for "read the raw, return the conclusion."
- A finished agent retains its context. Use **SendMessage** to ask it follow-ups (e.g. one more question about the guide it just digested) instead of spawning a fresh agent that must re-read everything.
- For large fan-outs (4+ parallel digests: multi-guide synthesis, community-survey query batteries), the **Workflow** orchestrator can run the fan-out/verify/synthesize shape deterministically — but it requires explicit user opt-in per invocation. Offer it; never launch it unprompted.

---

## 7. Current playbooks

Each domain playbook below has a thin wrapper **skill** in `.claude/skills/<name>/` that auto-triggers on matching detailed-scope requests and points back here — the playbooks remain the single source of truth. `verify-install` is wrapped as a manual `/verify-install` skill (no auto-trigger). The cursory-vs-detailed gate (section 1) stays cross-cutting in `CLAUDE.md`, not in the skills.

| Playbook | Covers | Status |
|---|---|---|
| [`dps-analysis.md`](dps-analysis.md) | Damage upgrade analysis: gear, tree, gems | Stable |
| [`verify-install.md`](verify-install.md) | Post-install / post-pull health check across all four MCP servers | Stable |
| [`atlas-planning.md`](atlas-planning.md) | Atlas node allocation, map mod blacklist, mechanic × build synergy, best map layouts | Stable |
| [`build-comparison.md`](build-comparison.md) | Compare two builds from pobb.in/poedb.tw URLs or local files — sub-agent-first digest, then tree/item/gem diff and targeted PoB simulation | Stable (sub-agent-first; not yet session-validated) |
| [`build-shortlist.md`](build-shortlist.md) | N-way (3+) build bake-off: value-function triage → cheap digest matrix + prune → tier-matched pairwise finals (via build-comparison) → decision doc in `guides/_comparisons/`; banks all per-candidate effort in the guide library | New (retrofit example: `_comparisons/league-start-3.29.md`) |
| [`snapshot-driven-build-guide.md`](snapshot-driven-build-guide.md) | Author a guide for a character with no external guide: import from PoE, save dated PoB snapshots, diff vs the previous snapshot, accrete a living guide in `build.md`'s Progression Log. Doc structure: [`build-progression-template.md`](build-progression-template.md) | Stable (session-validated 2026-06-30) |
| [`multi-stage-analysis.md`](multi-stage-analysis.md) | Framework for analyses too large for a single context window — checkpoint files, stage protocol, resume-after-compact | Stable |
| [`gear-shopping.md`](gear-shopping.md) | Trade site workflows, resistance/attribute math, stash scanning, price-check pitfalls | Stable |
| [`character-leveling.md`](character-leveling.md) | Milestone PoB builds (every 20 levels), gear schedule from stash, passive tree planning, Notes tab, and the player-facing doc pair `build.md` + `progression.md`. Companion doc: [`build-progression-template.md`](build-progression-template.md) (section registry + skeletons + layout conventions — read before authoring either doc) | Stable |
| [`tree-analysis.md`](tree-analysis.md) | Passive tree audit and reallocation: intent triage, node classification, connectivity/chain analysis, jewel socket safety, mastery node topology | Stable |
| [`league-transition.md`](league-transition.md) | End-of-league migration checklist: env var, character `meta.json` updates, new-league cache bootstrap; trigger when `get_active_leagues` shows ⚠ | Stable |
| [`build-optimization-sim.md`](build-optimization-sim.md) | Systematic gem/link/jewel optimization via live PoB sim — snapshot, sim each candidate, restore, rank by DPS-per-div. Full audit surface: support gem choice, gem quality, jewel dead-mod re-rolls, stat layer (reservation, HitChance, overcapped resists) | Stable (session-validated 2026-05-31) |
| [`budget-loadout.md`](budget-loadout.md) | Target build → ready-to-buy loadout under a stated budget: measure which items are essentials, assemble a complete `BUDGET` loadout, spend inside the ceiling, close the caps with rares, produce verified links, **order the purchases (providers before closers)**, generate the one-page to-do. Progress = ceiling / caps / green / receipt. Assets: [`assets/budget-loadout/`](assets/budget-loadout/) (page generator, template, loadout-XML recipe) | New (community contribution, session-validated 2026-11-19) |
| [`gem-socket-analysis.md`](gem-socket-analysis.md) | Socket colours/links/off-colours/empty-sockets + gem-to-socket binding via `get_socketed_gems` (API, authoritative) — owns the socket dimension; hands DPS-value to build-optimization-sim, purchases to gear-shopping. "Best gem for this empty socket?", off-colour checks, arrangement audits | Stable (tool + playbook built 2026-07-11) |
| [`community-survey.md`](community-survey.md) | Reddit/community consensus pass for a build archetype via Google AI Mode — parallel pitfall + improvement queries, result filter, build-plan.md update protocol. Post-guide-analysis pass or on-demand. | Stable (session-validated 2026-07-03) |
| [`stash-scanning.md`](stash-scanning.md) | Stash tab pricing and item evaluation via the undocumented character-window stash endpoint (working again as of 2026-11-18; may be withdrawn). Stash tools take an optional `league`. Documents 403/404 meanings, `score_rare`, and WealthyExile / OAuth as fallbacks. | Stable |
| [`crafting-lookup.md`](crafting-lookup.md) | Current mod pools, tier ranges/spawn weights, fossil/essence affinities, bench crafts via the craftofexile cache — routes crafting lookups to live data instead of training memory | Stable |
| [`gear-crafting-audit.md`](gear-crafting-audit.md) | **Breadth-first** sweep of the whole equipped loadout for cheap deterministic wins: open affixes with a *usable* bench craft (group-collision checked), empty anoint (oil-priced), missing quality, low-tier mods, and ilvl ceilings meaning "replace, don't craft". Ranks by gain-per-chaos; hands single-item design to `crafting-optimization.md` and replacements to `gear-shopping.md`. Routing table: [`../reference_data/crafting_index.md`](../reference_data/crafting_index.md) | New (session-validated 2026-07-31) |
| [`build-design.md`](build-design.md) | Design mode: convergence loop from an anchor (goal / mechanic / item / ascendancy / concept) through constraint bootstrapping, research, and validation. Produces the build profile + build plan that analysis playbooks consume (§2d). Companion docs: [`build-profile-format.md`](build-profile-format.md), [`PLANNING.md`](PLANNING.md) | Stable |
| [`guide-analysis.md`](guide-analysis.md) | Digest an external build guide into `character_data/guides/{archetype}/`: sub-agent transcript/article digestion, structured JSON entry, archetype README + synthesis updates, cross-version freshness check. Pairs with community-survey as the follow-up pass. | New (not yet session-validated) |
| [`knowledge-frameworks.md`](knowledge-frameworks.md) | Maintain the shared knowledge layers in `frameworks/` (style templates, cross-build tech database, farming strategy roster): survey → existence/obtainability gate → ✅/◐/⛔ label → dated ledger; league re-stamps at transition. | New (extracted from live sessions 2026-08-04) |
| [`crafting-optimization.md`](crafting-optimization.md) | *Deciding* what to craft: build-profile-scored mod selection (single slot or full item), Eldritch implicit choices, corruption-gamble EV tables, essence/fossil routes. Pool reduced by profile §3-4, finalists simmed in PoB, ranked by impact per expected cost. Craft-vs-buy comparison built in. | New (not yet session-validated) |

**Wishlist** (playbooks worth writing):
- `defense-audit.md` — EHP analysis, recovery sources, ailment immunity coverage, layered defenses. Lowest-hanging: the core tools already exist (`mcp__pob__analyze_defenses`, `check_boss_readiness`)
- `league-start-character-pick.md` — Annual workflow: guides + class meta + early-league economy. A real pick session (3.29, 2026-06) exists to mine for the task shape
- `loot-filter.md` — in-game filter maintenance via the `mcp__poe-trade-mcp__` filter tools (`get_filter_info`, `find_blocks`, `add_block`/`replace_block`/`remove_block`, `set_basetype_rule`, `kf_check`). These tools currently have zero playbook or skill coverage despite filter edits being multi-step and easy to get wrong
- `currency-trading.md` — economy workflows over `get_currency_rates`, `find_arbitrage`, `calculate_trading_profit`. Multi-step enough to qualify as "detailed" under §1, but currently uncovered

**Investigated and rejected** (don't re-propose):
- ~~poe.ninja builds/ladder API wrapper~~ ("what do ladder players of this build use in slot X") — researched 2026-07-08: poe.ninja's API docs **explicitly prohibit** third-party use of the builds API (internal, undocumented, "will be blocked"); the payload is schema-less protobuf with a hard breaking-change history, and misuse risks blocking the suite's *supported* economy endpoints (`ninja_lookup` etc.). Meta-convergence questions route instead through: `community-survey` slot-specific queries, the `guides/` library, or the user browsing poe.ninja/builds themselves and pasting findings.

---

## 8. Playbook format

Every playbook must have these sections in this order:

1. **Step 0 — Frame the work for the user**
   One sentence naming the playbook and the approach. Add task-specific narration notes (tool calls to announce, what to say when results come back). Do not re-state the general narration norms from section 3 above.

2. **Step 1 — Triage**
   3–5 questions via `AskUserQuestion` that gate data loads in Step 2. Every question must visibly change what gets loaded — if it doesn't, drop it. Auto-derive answers from available context before asking (e.g., read stash for budget before asking for budget).

3. **Step 2 — Data loads**
   Matrix organized as **Always load** / **Add if Q1 = X** / **Add if Q2 = Y**. Use exact tool names and `reference_data/` paths. "Pre-flight" entries (`get_context_usage`, league reference, character snapshot) can be listed here with a short note; the execution rules live in section 2 of this file.

4. **Step 3 — Analysis pattern**
   The actual work in order: identify bottlenecks → candidate fixes → cost/impact estimates → prioritized phases.

5. **Step 4 — Output shape**
   Where results go (typically `character_data/{Account}/{League}/{Character}/journal.md` or `build.md`) and what structure they take.

6. **Step 5 — Pitfalls**
   Concrete lessons from real sessions. Each entry must be a specific, falsifiable assertion — "Diamond Shrine does NOT grant ailment immunity" not "be careful with shrines." This section is the highest-value part of the playbook over time.

7. **Trust hierarchy** (omit — link here instead, or restate only if the task's source ordering differs meaningfully from the default in section 5)

---

## 9. Contributing a playbook

Playbooks that helped one session likely help everyone running similar work. If a recurring task in your sessions doesn't have a playbook, or an existing one is missing a pitfall you discovered, please PR it back. (The session-start hook nudges this: it announces — once each — uncommitted playbook drafts, playbook changes your clone has that the canonical repo doesn't (requires an `upstream` remote pointing at charleslucas/poe_mcp_suite), and playbooks missing their wrapper skill.)

1. **Fork** [poe_mcp_suite](https://github.com/charleslucas/poe_mcp_suite)
2. **Draft** in `playbooks/your-task-name.md` — use [`dps-analysis.md`](dps-analysis.md) as the reference example
3. **Test** in at least one real session — untested playbooks tend to have wrong data-load assumptions
4. **Open a PR** with: what task shape it covers, the triage questions, and the most important pitfall captured

Reviewing PRs: playbooks must solve a *recurring* shape, not a one-off; triage questions must affect Step 2; pitfalls must be specific and falsifiable; avoid duplicating content from `reference_data/` (link instead).
