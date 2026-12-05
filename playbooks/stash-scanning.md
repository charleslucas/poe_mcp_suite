# Playbook: Stash Scanning & Item Pricing

Evaluate stash tab contents to find items worth listing, items to vendor, and currency to invest. Uses the local algorithmic scorer (no GGG trade API calls) for rares and poe.ninja for named items.

Read `playbooks/README.md` first (cursory/detailed gate, pre-flight, context management, narration norms).

---

## Current status: stash access works (undocumented endpoint)

**Verified 2026-11-18:** `list_tabs` returned 80 Standard tabs and 25 Covens tabs through the POESESSID path
(`character-window/get-stash-items`). It had returned HTTP 403 from 2026-06 onward; whether GGG re-enabled it or
the earlier failure was a dead cookie is unknown.

**Caveat:** `character-window/*` is not in GGG's API Reference, and the developer docs say reverse-engineering
endpoints outside the documentation is against Terms of Use section 7i (see `legal_considerations.md`). It can be
withdrawn without notice, so keep usage human-scale and don't build anything that assumes it is permanent.

**League:** every stash tool takes an optional `league` (default `POE_LEAGUE`). A league where the account has no
character has no stash and returns **404** — pass `league="Standard"` for Standard tabs.

**If it fails:**
- **403 (code 6)** usually means the `POESESSID` is dead. A cookie ends when you log out of the website. Get a
  fresh one (see `INSTALL.md`) and update **every** server in `.mcp.json` that sets `POE_SESSION_ID`, then reload.
- **404 (code 1)** means no stash or character for that league/name. Check the `league` and `character_name` arguments.

**Alternatives that need no stash access:**
- `score_rare(item_text=...)` — Ctrl+C one item in-game; local scoring, no API call. Rares only; use `ninja_lookup`
  for named items.
- **[WealthyExile](https://www.wealthyexile.com)** — a community tool on GGG's official OAuth gateway that prices
  whole stash tabs.
- **Your own OAuth app** (`poe_auth`, documented `api.pathofexile.com/stash` endpoint) is the sanctioned route, but GGG's
  developer docs currently say new application registration is closed. If it reopens: register a public client,
  redirect URI `http://127.0.0.1:7878/callback`, add `POE_CLIENT_ID` to `.mcp.json`, run `poe_auth`. The tools then
  prefer OAuth automatically.

---

## Choosing what to scan

Follow the choice rule in [`README.md` §3a](README.md#3a--offering-choices-and-the-players-saved-preferences):
run what the request names, use the player's saved preferences, offer a list for anything still open.

### Request format

The short form is `scan <tab> [mode]`: "scan temp prices", "scan dump vendor". A `/` between tab and mode is
accepted and never required: "scan temp / prices". It earns its keep when a tab name has spaces
("scan Dump 2 / prices"). If a request could be read two ways without it, ask rather than guess.

### Which tabs

Players name tabs their own way: one quad tab called "Temp", several dump tabs, `_`-prefixed tabs. Resolve the
tab from `stash.scan_tabs` in the player's preferences (name or nickname); "scan prices" with no tab uses
`stash.default_tab`.

**First scan with no saved tabs:** call `list_tabs`, show the player their tab names, ask which ones are for
scanning (and any nickname), save the answer to `stash.scan_tabs`, then scan. Don't ask again. "Change my scan
tabs" reopens it.

Note: `scan_stash_tabs` only scans tabs whose names start with `_`. For any other tab, use `get_tab` +
`price_tab` by name (a `tab_names` argument is proposed upstream:
[poe-trade-mcp#3](https://github.com/charleslucas/poe-trade-mcp/issues/3)).

### Modes

"scan temp" with no mode: offer this list unless the player saved a `stash.default_mode`.

| Mode | Returns |
|---|---|
| *(none)* | Everything |
| `prices` | Rares flagged `should_trade_check` (or above the chosen `min_score`), plus uniques, gems and currency priced through `price_items` (poe.ninja) |
| `build` | Rares and uniques for a chosen character: matching slots, `required_level` at or below its level. Measure real upgrades with PoB `compare_items`; the scan only shortlists |
| `vendor` | What's left: low score and no market value |
| `faustus` | Items to list in Faustus's hideout shop, using the player's own Faustus settings (below) |

Until the `purpose` argument proposed in poe-trade-mcp#3 exists, apply the mode by filtering the `price_tab` /
`price_items` output yourself.

### How high to set `min_score`

There is no single right number: it depends on the character's level, the currency on hand, and whether the
player is gearing an alt (a modest rare that's junk on a main can be a fine twink; `required_level` shows who
can wear it). The scorer's fixed `should_trade_check` threshold (15) flags most rares: on one real 14-rare tab it
flagged 13, and the top four sold for about 1c each. So pick `min_score` from that context, offer it when it's
unclear, and save the player's answer if they want it kept. Score is triage, not price: confirm with trade.

### Copying results to clipboard history (Windows)

"scan temp prices, copy them" — or `stash.copy_to_clipboard: true` in the player's preferences — puts each
listed item into Windows clipboard history (Win+V) as its own entry, so the player can paste them one at a time
in the game.

- **Content:** the item's name and base, e.g. `Beast Hoof Stealth Boots`. One entry serves several uses: paste it
  into the stash search to find the item (if the search finds nothing, keep just the name part, "Beast Hoof"),
  then Ctrl+D / Ctrl+C it in game, or paste it back to Claude for a trade link.
- **Order:** copy in reverse, lowest-ranked first, so the best item ends up on top of Win+V.
- **Pace:** about a second between copies; copies made too close together can be dropped from the history.
- **Limit:** Windows keeps the last 25 entries, so copy at most 25 (say how many were left out).
- **How:** in PowerShell, `Set-Clipboard -Value $name; Start-Sleep -Milliseconds 1200` per item. Clipboard
  history must be on (Settings → System → Clipboard, or check `EnableClipboardHistory` = 1 under
  `HKCU:\Software\Microsoft\Clipboard`); if it's off, say so and list the names instead.
- **Not on Windows:** there's no equivalent; list the names for the player to copy.

### Faustus settings (each player's own)

Players run Faustus's shop very differently, so nothing here has a default. The first time a player asks for a
`faustus` scan, ask for and save under `faustus`:

- **Listing bar,** usually rising with level (e.g. ~1 alch early, then chaos, eventually a divine for one player;
  another might never list under 5c)
- **Price steps** for the shop tabs (e.g. doubling 1, 2, 4, 8, 16c…, or 1, 5, 10, 25c, or per item)
- **Step-down schedule** for unsold items, if any
- **What happens at the bottom step** (vendor, guild stash, keep)
- **Staging tabs** where scanned items wait before going to Faustus, if any

Then suggest which price step each listable item starts at. Whether the API can see Faustus's shop tabs (so
step-downs could be checked against what's listed) is an open question on poe-trade-mcp#3.

---

## Workflow

### Stage 0 — Pre-flight
```
mcp__poe-trade-mcp__list_tabs          # see all tab names and indices
mcp__poe-trade-mcp__cache_status       # check cache freshness
```

### Stage 1 — Load tab contents
```
mcp__poe-trade-mcp__get_tab(tab_name="dump")    # fetch and cache a specific tab
```
Or for all tabs with underscore prefix:
```
mcp__poe-trade-mcp__scan_stash_tabs(min_price=5)   # uniques worth ≥5c; see note below for rares
```
Its `rare_hits` filter on a price the scorer never sets (always 0), so it lists no rares. Use `price_tab` for rares.

### Stage 2 — Score the rares
```
mcp__poe-trade-mcp__price_tab(tab_name="temp", min_score=20)
```

Returns every rare (or those at or above `min_score`), highest score first, each with:
- `score` — triage score: higher = more worth a look. **Not a price.**
- `should_trade_check` — score is at or above the scorer's fixed threshold (15)
- `required_level` — level needed to equip it (useful for gearing alts)
- `good_mods` / `junk_mods` — counts of valuable and poor affixes
- `breakdown` — per-mod contribution
- `include_minion_mods` (argument, default true) — set false to score minion mods 0 for builds that don't use them

These fields arrive with [poe-trade-mcp#2](https://github.com/charleslucas/poe-trade-mcp/pull/2). On an older
poe-trade-mcp, `price_tab` takes `min_price` instead, and because the rare scorer's price is always 0 it lists
nothing at the default; pass `min_price=0` to see the rares.

Named items (uniques, currency, gems) are priced via poe.ninja:
```
mcp__poe-trade-mcp__ninja_lookup(name="Divine Orb")
```

### Stage 3 — Decision making

**Worth listing:** high score or `should_trade_check`, then **confirmed on trade** (or by the player's own Ctrl+D
check). A high score alone is not a price.
**Worth vendoring (recipe):** check for 3-link chromatic recipe, 20% quality recipe, etc.
**Worth keeping:** build-relevant mods the character needs

### Stage 4 — Record and act

For high-value finds, update `character_data/<Account>/<League>/<Character>/journal.md` with discovery and decision. For currency investments, check `currency_overview` to find the best conversion path.

---

## Single-item workflow (no stash access needed)

For evaluating individual items from your stash without bulk scanning:

1. Hover over item in stash in-game
2. Press Ctrl+C to copy item text
3. Call `score_rare` with the copied text
4. For uniques/currency: call `ninja_lookup` with the item name
5. Decision: list (trade confirms a price), vendor (recipe), or keep

For a full stash audit without bulk tools, work through items category by category — start with the highest ilvl rares since those have the best chance of high-value mods.
