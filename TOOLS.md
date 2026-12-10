# poe_mcp_suite — All Tools, By Category

A unified index of every MCP tool exposed by the suite. The suite bundles **three Claude-facing MCP servers**:

| Server | Prefix | Tools | Detailed doc |
|--------|--------|------:|--------------|
| **pob-mcp** | `mcp__pob__` | 124 | [pob-mcp/docs/TOOLS.md](pob-mcp/docs/TOOLS.md) |
| **poe-trade-mcp** | `mcp__poe-trade-mcp__` | 33 | [poe-trade-mcp/TOOLS.md](poe-trade-mcp/TOOLS.md) |
| **poe-data-mcp** | `mcp__poe-data-mcp__` | 19 | [poe-data-mcp/TOOLS.md](poe-data-mcp/TOOLS.md) |
| **Total** | — | **~176** | — |

PathOfBuilding's [`src/API/TOOLS.md`](PathOfBuilding/src/API/TOOLS.md) documents the *Lua-side* actions that pob-mcp wraps. Those are not Claude-callable directly — they're the underlying API.

Tools below are listed **by what they do**, regardless of which server hosts them. Look up specific descriptions in the per-server docs linked above.

## Which tool for which job

Several jobs can be done by more than one server's tools. Use the preferred one; the others' descriptions say "prefer X" (added 2026-12-04, suggested in suite issue #3).

| Job | Preferred | Also available |
|-----|-----------|----------------|
| Trade link for a search or an item | pob `generate_trade_url` / `generate_trade_urls` (built offline, no API call) | pob `search_trade_items`, trade `search_trade`, `search_by_item_mods` (API calls; only when the listing count matters) |
| Trade listings with prices | pob `search_trade_listings` | — |
| Price of a named item | trade `ninja_lookup` | data `price_check` (same source), pob `get_item_price`, trade `get_price` (local price history only) |
| Price of a specific item (gem level/quality, links) | trade `price_item` / `price_items` | — |
| Gem data (tags, per-level stats, quality) | pob `get_gem_detail` | data `get_gem_detail` (poedb, with PoB data filling gems poedb has no tooltip for), data `search_gem` (keyword search) |
| What can roll on an item | pob `list_craftable_mods_for_base` / `search_crafting_mods` | data `search_mods`; data `search_craft_mods` for Craft of Exile mod IDs |
| What a passive node grants | pob `search_tree_nodes` / `get_tree_node` | data `search_passive` / `get_passive_detail` (flavor text, wiki-style detail) |
| Comparing support gems | swap with `add_gem` / `remove_gem` / `toggle_gem`, read `lua_get_stats`; quality via `compare_gem_quality` | `analyze_skill_links`, `suggest_support_gems`, `compare_gem_setups`, `find_optimal_links` (deprecated: hand-written table, not PoB's calculations) |
| League names | pob `get_active_leagues` | pob `get_leagues` |
| Best-in-slot search weighted by the build | pob `generate_weighted_trade_query` (PoB's own weights, link built offline) | pob `find_weighted_trade_items` (API search, only for the match count) |
| "What if I equip / allocate / toggle X?" | pob `lua_simulate` (one calculation, nothing changed) | swap with `add_item` / `update_tree_delta`, measure, restore |
| Several real changes at once | pob `batch_modify` (all or nothing, rolls back on failure) | the individual tools one by one |
| Which damage type kills the character | pob `analyze_defenses` (max hit per type, lowest first; `sweep_resistances` for where a resistance stops paying) | `validate_build` (no max hits) |

---

## 🔧 Build File Management

Loading, saving, snapshotting, and exporting Path of Building build files.

| Tool | Server |
|------|--------|
| `list_builds` | pob |
| `analyze_build` | pob |
| `compare_builds` | pob |
| `get_build_stats` | pob |
| `get_build_notes` / `set_build_notes` | pob |
| `get_build_issues` | pob |
| `get_pob_warnings` — the exact lines behind PoB's "N Warnings" bar (unmet attribute requirements, unreserved mana, point overruns); `get_build_issues` does not cover these | pob |
| `export_build` / `export_build_summary` | pob |
| `save_tree` | pob |
| `snapshot_build` / `list_snapshots` / `restore_snapshot` | pob |
| `start_watching` / `stop_watching` / `watch_status` / `get_recent_changes` | pob |

## 👤 Character Import

| Tool | Server |
|------|--------|
| `lua_import_character` | pob |
| `lua_list_characters` | pob |
| `lua_import_pobb` / `lua_share_pobb` | pob |
| `get_character` / `get_character_pob` | poe |

## 🔌 Live PoB Connection (Lua Bridge)

Connecting to a running PoB GUI in TCP mode, or spawning headless LuaJIT.

| Tool | Server |
|------|--------|
| `lua_start` / `lua_stop` | pob |
| `lua_load_build` / `lua_new_build` / `lua_close_build` | pob |
| `lua_save_build` / `lua_reload_build` | pob |
| `lua_get_build_info` | pob |

## 📊 Calculated Stats & Configuration

| Tool | Server |
|------|--------|
| `lua_get_stats` | pob |
| `get_stat_breakdown` | pob ⭐ new |
| `get_calc_breakdown` | pob ⭐ new |
| `get_config` / `set_config` | pob |
| `set_enemy_stats` | pob |
| `set_character_level` | pob |
| `save_config_preset` / `load_config_preset` / `list_config_presets` | pob |
| `validate_build` | pob |
| `check_boss_readiness` | pob |
| `analyze_defenses` | pob |

## 🌳 Passive Tree — Data & Allocation

| Tool | Server |
|------|--------|
| `lua_get_tree` / `lua_set_tree` | pob |
| `update_tree_delta` | pob |
| `get_tree_node` | pob ⭐ new |
| `search_tree_nodes` | pob |
| `get_nearby_nodes` | pob |
| `find_path_to_node` | pob |
| `plan_tree_paths` | pob |
| `compare_trees` | pob |
| `refresh_tree_data` | pob |
| `optimize_tree` / `suggest_optimal_nodes` / `get_passive_upgrades` | pob |
| `suggest_masteries` | pob |
| `search_passive` / `get_passive_detail` | poe-data-mcp |

## 🌳 Passive Tree — Patches Overlay

For correcting GGG export staleness when it shows up; see [`reference_data/skilltree/PATCHES.md`](reference_data/skilltree/PATCHES.md) (inside the fork submodule) for the protocol.

| Tool | Server |
|------|--------|
| `get_tree_node_patch` | pob ⭐ new |
| `list_tree_patches` | pob ⭐ new |
| `report_tree_node_discrepancy` | pob ⭐ new |

## 🗺 Atlas Tree

Read-only access to atlas tree data via `reference_data/atlastree/` (our fork of GGG's atlas-export). Minimal parity — atlas allocation isn't API-visible, so no "from build frontier" pathing; atlas has no jewel-affects-nodes mechanic, so no jewel-awareness analogs.

| Tool | Server | Notes |
|------|--------|-------|
| `get_atlas_node` | pob ⭐ new | Single-node lookup; supports default/league/ruthless variants |
| `search_atlas_nodes` | pob ⭐ new | Keyword + node-type search across atlas nodes |
| `find_atlas_path_to_node` | pob ⭐ new | BFS shortest path between two atlas nodes (requires explicit `from_node_id`) |

---

## 💎 Passive Tree — Jewel Awareness

Comprehensive coverage of how socketed jewels affect the tree. All new this iteration.

| Tool | Server | Category |
|------|--------|----------|
| `find_jewel_affected_nodes` | pob ⭐ new | Timeless: identifies affected nodes |
| `get_tree_node_with_timeless_jewels` | pob ⭐ new | Timeless: returns transformed stats |
| `evaluate_threshold_jewels` | pob ⭐ new | Brawn / Lethal Assault / etc. trigger checks |
| `list_cluster_jewel_nodes` | pob ⭐ new | Large/Medium/Small cluster summaries |
| `list_radius_effect_jewels` | pob ⭐ new | Energy From Within / Healthy Mind / Might of the Meek / etc. |

## 🪙 Cluster Jewels (specialized)

| Tool | Server |
|------|--------|
| `search_cluster_jewels` | pob |
| `analyze_build_cluster_jewels` | pob |

## 👁 Specs, Item Sets & Loadouts

| Tool | Server |
|------|--------|
| `list_specs` / `select_spec` / `create_spec` / `delete_spec` / `rename_spec` | pob |
| `list_item_sets` / `select_item_set` / `create_item_set` | pob |
| `list_skill_sets` / `select_skill_set` | pob |
| `list_config_sets` / `select_config_set` | pob |
| `list_loadouts` / `select_loadout` | pob |
| `create_loadout` / `copy_loadout` — create all four sets under one title (a single-set family is shared, not duplicated) | pob |

## ⚔️ Gems & Skill Links

| Tool | Server |
|------|--------|
| `add_gem` / `remove_gem` / `toggle_gem` | pob |
| `set_gem_level` / `set_gem_quality` / `validate_gem_quality` | pob |
| `create_socket_group` / `toggle_socket_group` / `setup_skill_with_gems` | pob |
| `remove_skill` / `set_main_skill` / `get_skill_setup` | pob |
| `optimize_skill_links` / `gem_upgrade_path` / `compare_gem_quality` | pob |
| `analyze_skill_links` / `suggest_support_gems` / `compare_gem_setups` / `find_optimal_links` (deprecated) | pob |
| `search_gem` / `get_gem_detail` | poe-data-mcp |

## 🛡 Items, Flasks, Anointments

| Tool | Server |
|------|--------|
| `add_item` / `add_multiple_items` | pob |
| `get_equipped_items` | pob |
| `toggle_flask` | pob |
| `analyze_items` | pob |
| `find_item_upgrades` | pob |
| `find_best_anointment` | pob |
| `suggest_watchers_eye` | pob |
| `suggest_crafting` | pob |
| `search_crafting_mods` | pob ⭐ new |
| `list_craftable_mods_for_base` | pob ⭐ new |
| `analyze_item_mods` | pob ⭐ new |
| `search_master_crafts` | pob ⭐ new |
| `get_essence_detail` | pob ⭐ new |
| `search_eldritch_implicits` | pob |
| `calculate_mod_odds` | pob ⭐ new |
| `search_item` / `get_item_detail` | poe-data-mcp |
| `search_mods` | poe-data-mcp |

## 🧪 Crafting Research (Craft of Exile)

Live data downloaded from craftofexile.com and cached locally. Tools return current mod pools, tier ranges, spawn weights, and fossil/essence interactions. Run `update_craftofexile_cache` first if cache is empty.

| Tool | Server |
|------|--------|
| `craftofexile_cache_status` | poe-data-mcp |
| `update_craftofexile_cache` | poe-data-mcp |
| `search_craft_mods` | poe-data-mcp |
| `get_craft_base_items` | poe-data-mcp |
| `get_craft_tiers` (Share column = tier's chance among same-affix base mods at an item level) | poe-data-mcp |
| `get_fossil_info` | poe-data-mcp |
| `get_essence_mods` | poe-data-mcp |

## 🛒 Trade Search & Pricing

> ℹ️ Trade search tools return a **clickable trade URL + total count** (ExileExchange pattern) — they do not fetch listing details. User opens the URL in their browser. `price_item`, `price_items`, `price_tab`, `ninja_lookup`, `currency_overview` do not hit GGG's trade API and are unaffected.

| Tool | Server |
|------|--------|
| `generate_trade_url` / `generate_trade_urls` / `decode_trade_url` — build trade links **offline** (gzip+base64url, as PoB's "Buy similar"), derive filters from an equipped item, verify by decoding; `use_api: true` opts into one trade API request per link | pob |
| `search_trade_listings` (bounded listing fetch, max 10) / `trade_rate_limit` (local rate-limit state) | pob |
| `search_trade_items` | pob |
| `find_weighted_trade_items` | pob |
| `compare_trade_items` | pob |
| `get_item_price` | pob |
| `get_leagues` | pob |
| `compare_items` — equip each pasted candidate in a slot, read DPS/EHP/warnings, then restore the original and delete the test items | pob |
| `get_active_leagues` | pob ⭐ new |
| `search_stats` | pob |
| `search_trade` / `search_by_item_mods` | poe |
| `fetch_listing` | poe |
| `price_item` / `price_items` / `price_tab` | poe |
| `get_stat_ids` / `get_filter_info` | poe |
| `price_check` | poe-data-mcp |

## 💰 Economy & Currency

| Tool | Server |
|------|--------|
| `get_currency_rates` | pob |
| `find_arbitrage` / `calculate_trading_profit` | pob |
| `ninja_lookup` | poe |
| `currency_overview` | poe-data-mcp |
| `search_items` / `get_price` / `get_price_history` / `get_risers` / `get_fallers` / `get_movers` / `snapshot_status` — local price history; collect snapshots with `poe-trade-mcp/trend_watcher.py` | poe |

## 📜 Stash & Character API

> ⚠️ **`list_tabs`, `get_tab`, `scan_stash_tabs`, `find_items` use an undocumented endpoint** that works again as of 2026-11-18 but may be withdrawn. They take an optional `league` (default `POE_LEAGUE`). See [`playbooks/stash-scanning.md`](playbooks/stash-scanning.md) for 403/404 meanings and alternatives.

| Tool | Server |
|------|--------|
| `list_tabs` / `get_tab` / `scan_stash_tabs` | poe ⛔ blocked |
| `find_items` | poe ⛔ blocked |
| `score_rare` | poe |
| `price_tab` | poe (cache-only — populate cache with `get_tab` first) |
| `poe_auth` / `poe_auth_status` / `kf_check` | poe |
| `cache_status` | poe |

## 🎯 Loot Filter

| Tool | Server |
|------|--------|
| `find_blocks` / `get_block` / `add_block` / `remove_block` / `replace_block` | poe |
| `set_basetype_rule` | poe |

## 📚 Wiki & Reference Lookups

| Tool | Server |
|------|--------|
| `fetch_wiki_page` | poe-data-mcp |
| `fetch_reddit_post` | poe-data-mcp |
| `fetch_youtube_transcript` / `fetch_youtube_description` | poe-data-mcp |
| `parse_pob` | poe-data-mcp |
| `env_search` / `env_detail` | poe-data-mcp |

## 🛠 Build Goals, Leveling, Shopping

| Tool | Server |
|------|--------|
| `plan_leveling` | pob |
| `create_budget_build` | pob |
| `generate_shopping_list` | pob |

## 📈 Context & Session Management

| Tool | Server |
|------|--------|
| `get_context_usage` | pob |

---

## How tools are named

Claude sees every tool with an `mcp__<server>__<tool>` prefix. For example, `get_tree_node` (in the pob server) appears as `mcp__pob__get_tree_node` in Claude's context. When tools are described in narrative text, the prefix is usually dropped for readability.

## When a new tool ships

The per-server `TOOLS.md` is the source of truth; this file is a cross-server index. When adding or renaming a tool:

1. Update the relevant per-server `TOOLS.md` first.
2. Add the entry here under the right category.
3. Bump the tool count in the summary table above.

The total count is rough — some tools appear in multiple categories where they fit logically.
