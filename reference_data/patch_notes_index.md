# Patch Notes Index — links to official PoE patch notes & hotfix threads

**Purpose:** A bookmark index of **patch-note sources** — the primary record of *what changed* in each
version. Pairs with `freshness_index.md`: the freshness index says *which mechanics postdate the running
model* (and must be verified); this index is *where to read the actual change* that introduced or altered
them. When a freshness entry says "verify," the patch notes here are the authoritative diff.

**Committed (not cached):** travels with the suite (gitignore exception, like `freshness_index.md` and
`guide_sources.md`) — a curated link index is useful to every clone.

## How GGG publishes patch notes (so you know where to look)

- **News page** — https://www.pathofexile.com/news — every release gets a news post; the fastest "what's
  the latest version" check.
- **Forum patch-notes threads** — each release has a forum thread (full notes for major versions; shorter
  notes for hotfixes). GGG posts these **first**, before the wiki transcribes them. This is the **primary
  source**.
- **Version numbering:** `X.Y.0` = a league/expansion launch (big notes). `X.Y.0a`, `X.Y.0b` … `X.Y.0j` …
  = sequential **hotfix/point releases** during that league (small notes, often bug/balance fixes). The
  wiki usually only has a single `Version_X.Y.0` page; **individual point releases live on the forum**, so
  bookmark them here as they're encountered.
- **Wiki transcription** — https://www.poewiki.net/wiki/Version_history lists every version; each links to a
  `Version_X.Y.0`-style page. Good for searchable, consolidated notes once they're up.

## Discovery anchors (stable — start here for anything not yet bookmarked below)

| Anchor | URL |
|---|---|
| **poepatchnotes.com (aggregator — fastest single check)** | https://poepatchnotes.com/ |
| PoE News (latest releases) | https://www.pathofexile.com/news |
| Wiki — Version history (all versions) | https://www.poewiki.net/wiki/Version_history |

> **poepatchnotes.com** (third-party, verified useful 2026-07-07): full text of every patch, point release,
> and hotfix on one page — including the granular `X.Y.0j Hotfix 2`-level entries the wiki never gets —
> each with a `[Source]` link to the official forum thread. PoE1 and PoE2 on separate pages. Use it as the
> first stop when the session-start hook reports a game patch; the forum threads it links to remain the
> primary source for anything load-bearing.

---

## Bookmarked threads / pages by version

Append a row whenever a specific patch-notes or hotfix thread is encountered. Official forum thread =
primary; wiki Version page = consolidated transcription.

| Version | Type | Official forum thread | Wiki Version page | Patch line |
|---|---|---|---|---|
| **3.30.0e** | Point release | https://www.pathofexile.com/forum/view-thread/4021247 (2026-11-29; rolled back 3:57 PM PST for a crash, redeployed 8:01 PM PST) | — | Endgame fixes and QoL: **no skill, minion, passive or damage-calc changes**. **Skysunder** was unobtainable, now drops (Ridan, Afarud Commander, in Mirage areas). Enchantment currencies work on Nightmare Maps; Incursion Temples can be opened or itemised once fully upgraded, before all 12 incursions; Breach-spawned Rares always appear; Vaal Vessel map drops match the current map's tier; Sacred Flora pauses Delirium Fog 15s; Templar Vault anomalies wait for the Incarnation of Dread step; Delve Unusual Armour chest disabled. Crafting: some bench mods were not counted as Exclusive in Recombination (fixed); Orbs of Chance work on Sacred Flora. Crab Totem keyword text now explains the fallback to a normal Totem (text only). Lost Shipment chests drop items in T2 maps again. Checked 2026-12-02. |
| **3.30.0d** (+ Hotfixes 1–3) | Point release | 0d https://www.pathofexile.com/forum/view-thread/4017726 (2026-11-19) · HF1 4017837 (11-19) · HF2 4017887 (11-19/20) · HF3 4019056 (11-22/23) | — | Economy/league/endgame only: **no skill, minion, passive or damage-calc changes**. Currency: extra rarity always improves currency quality; Foulborn Exalted/Regal/Augmentation join the core drop pool; new **Originator's Exalted Orb** (Nightmare/rare maps) and **Primordial Exalted Orb** (reveals a random Exotic Exalted Orb; not in Ruthless); Genesis Tree currency sub-tree changes (Mutation Cultivation, Flawed Seeds replaced). Covens: Divine/Annulment Fate rewards need 2 copies (was 3); Fate counter per area; Depraved Trinity (Abomination map) is the only boss with the Covens empowerment and drops all its items. Endgame: more Cluster Jewels from Delirium (scale with Atlas Drops), bigger Simulacrum Splinter stacks, Blight lane changes, new Abyss and Incursion Thread mods, Beyond bosses drop Exceptional Supports. HF1: **The Covetous Dark** Blind permanence fix; Headhunter can no longer steal an immobilising Abyssal mod; Abyssal monster phys DoT lowered. HF2: Fate shield resistance transformation fix, Evolving Shrine Witch of the Woods nerf. HF3: Windows 7 client launch fix only. Checked 2026-11-25. |
| **3.30.0c** | Point release | https://www.pathofexile.com/forum/view-thread/4017172 (2026-11-18) | — | League/atlas balance only: **no skill, minion, passive or damage-calc changes**. Threads: per-league bonus stat at 3/6/8 Threads; guaranteed Thread mods scale (1–3 → ≥1, 4–7 → ≥2, 8+ → ≥3); smoother/lower toughness; new Thread mods; Thread vendor recipe. Fates: empowerment damage reduced; Savage/Pestilent/Sadist extra bosses always drop their Viscera; new high-tier chase rewards (Divines, Mirror Shard, Fracturing Orb, Hinekora's Lock, gem mods on amulets). Viscera: stash-tab affinity + vendor recipe. Runic monsters +20–30% items/XP; Betrayal/Bestiary rarity up; Abyssal Consorts weaker. New atlas notables Celestial Presence, Runic Distortion; Phantom Anomalies triggers on Shaped Region completion. Items: Locus of Corruption on implicit Glimpse of Chaos keeps the implicit; gear-slot penalty reductions capped at 100%. Campaign 3.30 bosses slightly tougher. Checked 2026-11-18. |
| **3.30.0b** (+ Hotfixes 1–4) | Point release | 0b (restartless) https://www.pathofexile.com/forum/view-thread/4014963 (2026-11-14) · HF1 4015085 (11-14) · HF2 4015564 (11-15) · HF3 4015683 (11-15) · HF4 4016174 (11-16) | — | 0b: Covetous Shrines no longer +20% damage taken; Gwennen Take-a-Chance UI; Wickerman voice-line fix. ⚠ **Build-relevant:** **HF1 fixed "Damage taken Recouped as Life" (was broken at launch)**; imbued gems keep their support when double-corrupted. HF2: Fate nerfs (Crowkeeper T3 no Culling Strike, Wildfire walls), Corpse Rose Goreblossoms no longer hit allies. HF3: dangerous Thread mods gated to area lvl 73/80+, Fate tripling rule, Bestiary mods scale toughness. **HF4: Viscera no longer count as equipped items** (e.g. Malachai's Vision); Veiled Chaos on veiled items. Checked 2026-11-17. |
| **3.30.0 Hotfixes 1–3** | Hotfix | https://www.pathofexile.com/forum/view-thread/4014378 · 4014442 · 4014475 (2026-11-13) | — | Crashes; abyssal-monster phys DoT bug; Bestiary-thread explosion hitting players; Mirage border visual. **No build impact.** |
| **3.30.0** | League launch | https://www.pathofexile.com/forum/view-thread/4013680 ("Content Update 3.30.0 — Path of Exile: Covens of Umbra", posted 2026-11-10) | https://www.poewiki.net/wiki/Version_3.30.0 | **3.30 Covens of Umbra** (launched **2026-11-13** PST). Scarabs → Threads, atlas-tree + loot rework, **Mirage cored**, Atziri→Temple. Digested → `leagues/covens_3.30.md`; indexes rolled 2026-11-17. |
| **3.29.3d** | Point release | https://www.pathofexile.com/forum/view-thread/4013659 (2026-11-10) | — | End-of-Allflame migration patch (characters migrate over a few hours / via char-select). **No build impact**; says nothing about what goes core. |
| **Covens of Umbra (3.30) reveal** | Announcement | https://www.pathofexile.com/forum/view-thread/4012710 (ExileCon, 2026-11-06) · reveal page https://www.pathofexile.com/covens (JS-rendered: read via Playwright) | — | Launches **2026-11-13 (PST)**; GGG's text never says "3.30". League: **Covens** — disrupt covenite rites, pick **Fates** for the area boss (harder + richer), boss **Viscera** go on your **Wickerman** (every campaign + map boss has one; Grim Fates → Pinnacle Viscera; Coven Queen boss). ⚠⚠ Endgame: **SCARABS REMOVED** → replaced by **Threads of Creation** (set in the map device; apply a chosen league mechanic, scale rarity+difficulty, chance of augment effects); **Atlas tree completely overhauled** (old scarab effects become guaranteed atlas wheels); almost every endgame league mechanic changed; **Mirage → core** (whole-map mirages, Saresh harder); **loot rework** (tiered unidentified magic/rare drops at endgame; map/monster rarity improves ALL drop types). New uniques (unnamed). No skill/minion/ascendancy changes stated yet — full patch notes not posted as of 2026-11-09. PoB prep visible: PR #10419 "Add Wickerman equipment support". GGG tree-export preview not yet published (Allflame's came 2 days pre-launch). |
| **3.29.3c** (+ Hotfix) | Point release | https://www.pathofexile.com/forum/view-thread/4012720 (2026-11-05) · hotfix https://www.pathofexile.com/forum/view-thread/4013354 (2026-11-08) | — | One bullet each: support for the upcoming announcement + new Supporter Packs; Ancient Artificer pet bench-access fix. **No build impact.** A further unannounced client update landed 2026-11-09 (exe + bundle index + a few bundles, small) — no patch notes (re-checked 2026-11-10: still none; most likely end-of-league housekeeping). |
| **3.30 timeline (announcement)** | Announcement | https://www.pathofexile.com/forum/view-thread/4010618 (2026-10-12) | — | Next PoE 1 expansion (name unannounced) revealed at **ExileCon 2026 (November)**; **launches 2026-11-13 (PST)**. ⚠ **Allflame ends 2026-11-09 1:00 PM PST** — run `league-transition.md` then. Checked 2026-10-18. |
| **3.29.3b** (+ Hotfixes 3–7, 2 maintenances) | Point release | 3.29.3b https://www.pathofexile.com/forum/view-thread/4001117 (2026-09-04) · HF3 3997633 · HF4 3999213 · HF5 3999365 · HF6 3999550 · HF7 4000431 (2026-08-16 → 08-30) · maint 3999706, 4002803 | — | Trade/UI/bug fixes only (Sovereign loot chest, Cursed Ducat migration lockout, untargetable Allflame essence rares, trade-URL encoding). ⚠ Minor item-data changes: **Pearl of Tsoatha** can no longer roll Flamewood Totem Support; corruption-implicit rates fixed (Minimum Power Charges now rollable on shields/amulets; Minimum Frenzy Charges no longer double-weighted). **No skill/tree/ascendancy/minion balance.** Nothing posted 2026-09-08 → 10-18. Checked 2026-10-18. |
| **3.29.3 Hotfixes 1–2** | Hotfix | https://www.pathofexile.com/forum/view-thread/3996584 · https://www.pathofexile.com/forum/view-thread/3996608 (2026-08-12) | — | Currency Exchange text size, instance crash, Trade Market translation. **No build impact.** |
| **3.29.3** | Point release | https://www.pathofexile.com/forum/view-thread/3996516 (2026-08-12) | — | 6 new Cursed Ducats for the Voyage Planner, border-modifier keybind, further enemy-mercenary damage nerfs. ⚠ **THREE build-relevant items:** (a) **Small Cluster Jewel modifiers can now be swapped via Genteel's Ducat** — a new deterministic crafting route; (b) **fixed Pact of Ghorr not empowering Desecrate**; (c) **fixed Pearl of Tsoatha unequipping sometimes despawning spectres**. (b) and (c) are minion/spectre behaviour. ⚠ **PoB 2.67.2 predates this patch.** |
| **3.29.2 Hotfix 3** | Hotfix | https://www.pathofexile.com/forum/view-thread/3995749 (2026-08-09) | — | Valdo map Bismuth ore completion; Impenetrable Bastion mercenary cooldown scaling. **No build impact.** |
| **3.29.2 Hotfix 2** | Hotfix | https://www.pathofexile.com/forum/view-thread/3994902 (2026-08-06) | — | ⚠ **Unique rework:** **Hand of the Fervent** — Sacrificial Zeal now grants Added Spell Damage equal to 25% of the skill's mana cost, capped at max spendable. Single-change patch. |
| **3.29.2** (+ Hotfix 1) | Point release | https://www.pathofexile.com/forum/view-thread/3994431 · hotfix https://www.pathofexile.com/forum/view-thread/3994498 (2026-08-05) | — | Large league QoL pass (Allflame capsules, altar conversion rates, chart mods → item rarity), crafting bench in the Menagerie, enemy-mercenary damage nerfs, Abyss drop/XP buffs. ⚠ **Two behaviour changes:** **From Below** ascendancy notable now prevents **all** forms of recovery (bug fix, but real behaviour); Chromatic Orb + Abyssal Socket interaction. No skill/gem/tree balance. |
| **3.29.1** (+ Hotfix, + Maintenance) | Point release | https://www.pathofexile.com/forum/view-thread/3991672 · hotfix https://www.pathofexile.com/forum/view-thread/3991769 · maint https://www.pathofexile.com/forum/view-thread/3991893 (2026-07-30) | — | League (Charts/Voyages/Dredge) improvements, mercenary balance, new Atlas notable **Contract Killers**, bug fixes. ⚠ **MINION-RELEVANT:** **`Coursing Current Support` can now support Minions and their Skills** — a new support option for every minion build. Also Crab Totem AI fix, Hydrosphere stat-display fix. No tree/ascendancy/unique changes. |
| **3.29.0 Hotfixes 2–3** | Hotfix | https://patchbot.io/games/path-of-exile/articles/924-3290-hotfix-3 (mirror; ~2026-07-28) | — | Post-3.29.0b client patches. ⚠ **Abyss-socket enforcement:** items with MORE Abyssal Sockets than their explicit mods allow are **disabled/unequippable**; illegal empty sockets auto-convert to white on login (relevant to Stygian Vise / Darkness Enthroned users). Also: Sovereign's Lantern auto-placement reliability, longer Chart escape timers, client/server crash fixes, Mercenary-spawn blockages in Toxic Conduit. **No build-mechanic changes** — indexes unaffected. Checked 2026-07-31; index swept forward to 3.29.3 on 2026-08-11. |
| **3.29.0b** | Hotfix / point release | https://www.pathofexile.com/forum/view-thread/3989412 (posted ~2026-07-27) | — | 3.29 Allflame launch-week QoL: league-mechanic tuning (lantern shrink timer ~60% slower, lantern/chart reward buffs, chart access from the Bathysphere, strongbox/Vesper/crab-nest tuning) + crash/bug fixes. Preceded by hotfixes 1–3 (drowning action-speed debuff −33%, blank trade-tab fix, crashes). **No character build-mechanic changes** (no skill/gem/passive/ascendancy/item balance) — freshness/mechanics indexes unaffected. |
| **3.29.0** | League launch | https://www.pathofexile.com/forum/view-thread/3985332 (posted 2026-07-16) | https://www.poewiki.net/wiki/Version_3.29.0 _(not yet populated at bookmark time)_ | **3.29 Curse of the Allflame** (launches 2026-07-24). Digested → `leagues/Allflame.md` (with drill-down ledger) |
| **3.28.0j** | Hotfix / point release | https://www.pathofexile.com/forum/view-thread/3974219 (posted ~2026-06-23) | — | 3.28 Mirage cycle; notes also cover the concurrent **Return of the Ancestors** event league |
| 3.28.0 | League launch | _(add when bookmarked)_ | https://www.poewiki.net/wiki/Version_3.28.0 | 3.28 Mirage |
| 3.27.0 | League launch | _(add when bookmarked)_ | https://www.poewiki.net/wiki/Version_3.27.0 | 3.27 Keepers of the Flame |
| 3.26.0 | League launch | _(add when bookmarked)_ | https://www.poewiki.net/wiki/Version_3.26.0 | 3.26 Secrets of the Atlas |
| 3.25.0 | League launch | _(add when bookmarked)_ | https://www.poewiki.net/wiki/Version_3.25.0 | 3.25 Settlers of Kalguur |

> ✅ **Resolved (2026-06-29):** 3.28 = **Mirage** (confirmed). The 3.28.0j notes reference **Return of the
> Ancestors** because it's a separate **~3-week event league** (2026-06-25 → 07-16) running *inside* 3.28
> Mirage (same client, same ladders) — not the 3.28 expansion. It's strongly build-relevant (alternate
> Phrecian ascendancies + Forbidden Tattoos). See `leagues/return_of_the_ancestors.md` and the freshness
> index entry.

## Maintenance

- Bookmark each point release (`X.Y.0a..z`) here as it's encountered — the forum is the only place most live.
- At a **league launch**, add the new `X.Y.0` row (forum thread + wiki page) and start its point-release chain.
- Keep `freshness_index.md`'s "Source bookmarks" in sync — it points to the wiki Version pages; this file adds
  the forum threads + the granular point releases.
