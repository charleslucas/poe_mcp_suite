# Issues — poe_mcp_suite

Cross-cutting issue tracker for the whole suite (pob-mcp, poe-trade-mcp, poe-data-mcp, the PathOfBuilding fork, skills/playbooks, Claude integration). Lives at the top level rather than per-subdir because most issues touch multiple components or are easier to triage in one place.

**Entry format:** short title (`### ...`), 1–3 sentence description, a **Repro:** line where applicable, and a single-line **Affects:** scope. Move resolved entries to the *Closed* section at the bottom with a one-line note.

**For roadmap / feature work** (open items, deliberately-not-doing decisions, completed roadmap), see [`pob-mcp/TODO.md`](pob-mcp/TODO.md). This file is for *bug-style* issues and behavioral surprises — things that are broken, misleading, or under-investigated, not features-we-haven't-built-yet.

---

## Open — tool quality / bugs

### `analyze_skill_links` / `suggest_support_gems` give heuristic, mostly wrong advice

Both rate gems from a hand-written 38-gem table in `pob-mcp/src/services/skillGemService.ts`: seven active skills (minions, Animate Guardian, Holy Relics) and five archetypes. Any other skill gets no tags and the "Generic" archetype, and the table spells supports with a " Support" suffix PoB's names lack, so even known supports never match. "Est. DPS Increase" figures are fixed guesses, not PoB calculations.

**Repro (2026-12-04):** live Cyclone of Tumult build: no tags, archetype Generic, all six supports "Suboptimal", while `suggest_support_gems` on the same setup says "appears optimal".
**Origin:** upstream pob-mcp (Ian Andersen), "Phase 11 – Skill Gem Recommendations" (2025-11-01), described there as a "curated gem database (20+ support gems)"; touched only for minion archetypes and Awakened→Exceptional (2026-03).
**Same table also drives** `compare_gem_setups` (prints "Live DPS simulation per-setup is not yet supported" and compares structure only), `find_optimal_links` and `validate_gem_quality`. Only `compare_gem_quality` actually re-runs PoB per option.
**Status (2026-12-04):** `analyze_skill_links`, `suggest_support_gems`, `compare_gem_setups` and `find_optimal_links` are marked DEPRECATED in their descriptions, pointing to the build-optimization-sim playbook's swap-and-measure loop (`add_gem` / `remove_gem` / `toggle_gem` + `lua_get_stats`) and `compare_gem_quality`. Remove them in a later release. `validate_gem_quality` stays (its quality/level checks are generic); its description now says the Exceptional suggestions only cover the table's supports.
**Affects:** pob-mcp `analyze_skill_links`, `suggest_support_gems`, `compare_gem_setups`, `find_optimal_links`, `validate_gem_quality`.

### `compare_trade_items` definition and handler disagree

The definition asks for `item1_name`, `item2_name` and `league`; the handler reads `item_ids` (and `build_context`), so every call returns "No item IDs provided for comparison." Found 2026-12-04 while checking required arguments in the router refactor.
**Affects:** pob-mcp `compare_trade_items` (trade API tools only).

---

## Open — Claude.ai web integration

### HTTP/SSE transport not implemented — servers are stdio-only

All three MCP servers (pob-mcp, poe-trade-mcp, poe-data-mcp) currently use stdio transport, which works for Claude Code (subprocess model) but not Claude.ai web (which requires HTTP/SSE transport + a publicly accessible URL).

**Remaining work per server:**

- **poe-data-mcp** (easiest): Uses `FastMCP` which already supports `mcp.run(transport="sse", port=...)`. Change `server.py` to accept a `--transport sse --port N` flag. ~10 lines.
- **poe-trade-mcp**: `mcp_server_utils.py` shim hardcodes `stdio_server()` and ignores the port arg. Replace with SSE transport when a `--http` flag is passed. ~20 lines. Each sub-server or `poe_all.py` needs to accept the flag.
- **pob-mcp** (most work): Node.js MCP SDK has `SSEServerTransport` available but it's not wired in. Need a `--http --port N` startup mode that starts `SSEServerTransport` instead of `StdioServerTransport`. ~50 lines.

**Intended user experience once done:**
1. Start servers in HTTP mode
2. Run `cloudflared tunnel --url http://localhost:PORT` for each server (free, no account)
3. Add the tunnel URLs to Claude.ai Settings → Integrations
4. Full tool access from Claude.ai web, with credentials staying local

See `INSTALL.md` → "Step 6 (optional)" for the full intended setup guide.

**Note:** This preserves the git/PR contribution model. Each user runs their own instance; no shared server is needed. The playbooks and CLAUDE.md remain in the repo as before.

---

## Resolved — stash API access

### Legacy stash endpoint responds again (verified 2026-11-18)

`list_tabs` returned 80 Standard tabs and 25 Covens tabs with a fresh `POESESSID`. Stash tools now take an optional
`league`; a league with no character on the account returns 404. A `403 {"code":6}` from `character-window/*` usually
means a dead cookie: check `https://www.pathofexile.com/my-account` with it (200 = alive, 401 = dead). The endpoint is
undocumented (ToS 7i caveat in `legal_considerations.md`) and may be withdrawn again.

The original report follows for history.

### (2026-06) Stash scanning blocked: GGG disabled legacy character-window stash endpoint

`list_tabs`, `get_tab`, and `scan_stash_tabs` use `poe_lib.py`'s two-path design:
1. **OAuth** (if `client_id` + tokens): hits `api.pathofexile.com/stash/{league}` — requires developer app registration
2. **POESESSID fallback**: hits `character-window/get-stash-items` — returns **HTTP 403 Forbidden (code 6)**

GGG has shut down the legacy `character-window/get-stash-items` endpoint for stash access while keeping `character-window/get-items` (character equipment) alive. The fallback code is correct but the endpoint it targets is no longer accepting requests.

**The only working path** is OAuth registration at `pathofexile.com/developer`, which is designed for public-facing applications and is onerous for a personal tool (full review process, requires justification for each scope).

**Impact:** `price_tab` and `scan_stash_tabs` are blocked — these are cache-read-only tools (no GGG calls during pricing) but can't populate their cache without a working `get_tab`. The stash scanning workflow cannot be used or playbookeduntil this is resolved.

**Possible directions:**
- Accept the limitation: stash scanning requires developer OAuth registration
- Investigate if GGG's public stash stream (`/api/public-stash-tabs`) offers an alternative path (public listings only, not your own stash)
- Document the stash scanning workflow anyway (what it would do) so it's ready when OAuth is eventually set up

**Repro (2026-06-04):** `list_tabs` → `HTTP 403: {"error":{"code":6,"message":"Forbidden"}}` despite valid POESESSID in env. Character endpoints (`get-items`) work fine with the same POESESSID.

---

## Resolved — PoB loadouts / mixed set state (2026-11-19)

PoB has no loadout object: `buildMode:SyncLoadouts()` (`Modules/Build.lua`) builds the dropdown from tree
specs, item sets, skill sets and config sets that share a title (a family with one set is a wildcard;
`{id}` in a title links sets by id). Switching only the tree and gear (`select_spec` + `select_item_set`)
left another loadout's gems and config active, and PoB happily computed plausible stats for the mix
(reported by a community fork: Chaos −52 with capped elemental resists).

**Fixed** by `list_loadouts` / `select_loadout` plus `list/select_skill_set` and `list/select_config_set`
(adopted from that fork, with review fixes): selection goes through the listed loadout rows, set matching
is exact like PoB's, incomplete loadouts are refused unless `allowPartial`, and colour codes are stripped.
Also fixed: `select_spec` now calls `SetActiveSpec`, so each spec's own jewels are socketed (it used to keep
the previous spec's jewels). Tests: `PathOfBuilding/src/API/tests/loadouts_test.lua`,
`pob-mcp/tests/unit/loadoutHandlers.test.ts`; live-tested on the `_loadout-test` builds.

---

## Open — data persistence

### Hand-curated knowledge in gitignored caches doesn't survive a fresh clone

`reference_data/` and `character_data/` are both gitignored, treated as regenerable per-machine caches:

- `reference_data/` is meant to regenerate from poewiki + GGG patch notes + GGG repo submodules (skilltree, atlastree). README documents the regen path.
- `character_data/` is a junction to `%APPDATA%/poe_claude_data/` (Windows) — per-machine user state, never intended to be committed.

Two kinds of content have crept into these dirs that **are not regenerable** from any wiki fetch or import:

1. **FRESHNESS CHECKLIST entries in `reference_data/leagues/<league>.md`** — hand-curated "this patch's mechanic diverges from Claude's pre-2024 knowledge" notes. Example added 2026-05-29: *The Unseen Hand (Nameless bloodline) grants a 3rd ring slot in 3.28 Mirage.* A regen from poewiki re-fetches the league mechanic content but loses these curated divergences. The whole point of the checklist is durable freshness support across sessions, so losing it on reclone defeats the design.
2. **`character_data/<Account>/<League>/<Character>/build.md`** — per-character upgrade plans, gap analyses, decision rationale, deferred follow-ups. Built up across multiple sessions. Exists only in the user's `%APPDATA%`. A fresh clone, a different machine, or a wiped junction has zero of it. Same for the per-character journal entries.

Both kinds of content are human/Claude-authored *analysis*, not cache data. They survive only as long as the local `%APPDATA%` and the local `reference_data/` survive — not across reclones, machine swaps, or repo sharing.

**Possible directions** (no decision yet):
- Carve out a committed sibling for the durable parts — e.g. `reference_data/divergences/<league>.md` *not* in `.gitignore`, while keeping the regenerable mechanic data ignored. Same shape for per-character: commit a slim `character_data/notes/` while keeping bulky imports/snapshots/buffers ignored.
- Accept the loss and require active sessions to repopulate by re-importing characters and re-running the freshness check from scratch.
- A hybrid: auto-export the durable parts to a committed `KNOWLEDGE.md` (or per-area files) on a hook / periodic basis, treating the gitignored caches as authoritative working state.

**Affects:** any session that depends on prior cross-session knowledge accumulation — most notably the freshness-check axis (defeats its own purpose if the curated entries vanish), and per-character build planning continuity.

---

### ~~Non-affiliation notice missing from trade tool outputs~~ ✅ Fixed 2026-05-31

Added `NON_AFFILIATION_NOTICE` constant to `poe_trade.py`; included in JSON output of `search_trade`, `search_by_item_mods`, and `fetch_listing`. pob-mcp tools already had it added earlier the same day.

---

### ~~`poe-trade-mcp` trade tools lack Bottleneck-style rate limiting~~ ✅ Improved 2026-05-31

`poe_trade.py` now parses `X-Rate-Limit-Ip`/`X-Rate-Limit-Account`/`X-Rate-Limit-Client` response headers and dynamically adjusts the inter-request interval (with 25% safety margin). Also uses `Retry-After` header value on 429 responses instead of fixed wait times. Floor remains 1.5s. Cross-process coordination with pob-mcp's Bottleneck limiter is still not possible (separate processes), but the header-driven approach means each process self-tunes to GGG's actual observed limits.

---

## Open — PoB calc behavior

### Trinity Support resonance not modeled in default calc

Leveling Trinity 1 → 20 in a Cyclone + Void Shockwave conversion build produced **0 DPS change** in PoB's calc (TotalDPS identical to one significant figure across multiple reads). Either PoB requires an explicit Resonance config toggle that isn't on by default, or its calc doesn't simulate the resonance build-up at all (Trinity's effect is per-hit-accumulated, which static stat calcs may not capture).

Worth confirming the true state — search PoB's calc config UI for Trinity/Resonance options, or trace `Trinity` references in `Calcs/`. If PoB genuinely doesn't model it, document in our wrapper docs (`get_stat_breakdown`, `get_calc_breakdown`, `suggest_support_gems`) so we don't recommend leveling Trinity expecting a measurable PoB number.

**Repro (2026-05-29):** Trinity at level 1 in MirageSixFingeredMan's main 6-link. `set_gem_level(group=5, gem=6, level=20)` → no change to TotalDPS, AverageDamage, CritMulti, or any other offense stat read via `lua_get_stats`.
**Affects:** DPS analysis of conversion / multi-element builds that use Trinity Support.

---

## Open — hook integration

### Tiered context-usage hooks (80% / 90%) + debug the 70% hook

`get_context_usage` (pob-mcp) is wired to a `PreToolUse` warning hook at 70% in `.claude/settings.json`. User flagged that the 70% hook may not be firing reliably, and asked about adding additional tiers at **80%** and **90%** for escalating urgency.

Tasks:
1. Reproduce the 70% hook miss — check whether the hook's gating condition is correct, whether `get_context_usage` returns timely data on every tool call, and whether there are race conditions when many tools fire in parallel.
2. Add 80% and 90% tier hooks with progressively stronger language (e.g. "consider compacting" → "compact recommended" → "compact now — context is critical").
3. Verify all three fire at the correct thresholds during a deliberately context-heavy session.

**Affects:** session ergonomics — without reliable hooks, the model has to self-poll `get_context_usage` and may miss the compact window.

---

## Closed

- **`.xml` extension mismatch across file-based tools** — fixed 2026-12-04. `restore_snapshot` already added the extension; now every tool that reads a saved build (`buildService.readBuild`, ~28 callers including `analyze_skill_links` / `suggest_support_gems`) does too, through one `buildFileName()` helper. `lua_load_build` was fixed in pob-mcp PR #2.
- **`analyze_skill_links` / `suggest_support_gems` were file-only** — fixed 2026-12-04. With no `build_name` they read the build open in PoB (disabled groups and gems skipped, skill gem first, default = main socket group); with `build_name` they read the saved file as before.
- **`get_skill_setup` didn't list support gems** — found already fixed 2026-12-04: it lists every gem with level/quality and tags supports `[support]`.
- **`get_build_issues` phantom empty jewel sockets** — found already fixed 2026-12-04: only sockets whose passive node is allocated are counted.
- **`export_build_summary` Main Skill blank** — verified fixed live 2026-12-04: the Main row reads "Raise Zombie + Summon Phantasm + Minion Damage" on a 3.30 build.
- **Baseline Speed jump across `remove_gem` + `add_gem` + restore + reload** — not reproducible 2026-12-04 on PoB 2.69.0 (Cyclone scratch build): Speed held at 11.49 through remove / swap / restore / reload while damage fell and returned exactly. The May repro predates the fixes that made `restore_snapshot` accept bare names and reload the live session, so the "restored" state it measured was probably never restored. Reopen with a fresh repro if it recurs.
