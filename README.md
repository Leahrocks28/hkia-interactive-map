# Island Adventure Tracker 🌸

Fan-made interactive map and material checklist for **Hello Kitty Island Adventure**.

**Website:** https://leahrocks28.github.io/hkia-interactive-map/

## Current features

- Five map images: Friendship Island, Merry Meadow, Cloud Island, City Town, Crystal Court.
- Zoom and pan (Leaflet).
- Daily material catalog with basic regional hints, searchable editor, draggable markers.
- Collected/uncollected tracking, filters, and daily reset at midnight in `America/Denver`.
- Export/import local marker positions using JSON.
- Shared public marker database in `markers.json`, currently containing seven **unverified historical Apple estimates** from a 2024 fan map.

## Editing markers

1. Open the website and select the correct island.
2. Select **Enable editor** and a material from the catalog, or enter a custom name.
3. Click on the map to add a marker; drag it to refine its position.
4. Click **Export marker database** to download a backup.
5. To publish verified marker locations for everyone, replace the contents of the root `markers.json` on GitHub with your exported JSON array.

**Important:** Local browser markers are not automatically published to GitHub or synchronized between devices. The first-visit loader uses the shared `markers.json` file, but previously saved local positions take precedence. **Reload shared markers from GitHub** replaces your local marker positions (export first).

## Data accuracy

The material picker includes a starter catalog plus 40 sourced resource-by-region entries from `resource-locations.json`. Some names overlap across islands, and the guide is **not yet exhaustive**. Regional descriptions are broad hints, not confirmed individual spawn coordinates. The icons currently displayed are emoji placeholders, not original in-game assets. Seven Apple candidate locations were visually identified on the 2024 Hachi / @lsonus resource image supplied in the conversation, geometrically aligned to a screenshot of the current island image, and stored as `historical-map-unverified`. They are approximate and must be checked in-game; the remaining material coordinates are not yet populated.

Reference: [Official wiki — Materials](https://hellokittyislandadventure.wiki.gg/wiki/Materials) and [Game Mechanics](https://hellokittyislandadventure.wiki.gg/wiki/Game_Mechanics). Materials can accumulate for up to three days. Daily reset is based on the game's Mountain Time clock.

## Repository layout

- `index.html` — complete frontend
- `resource-locations.json` — sourced regional resource guide (40 entries with daily totals; **not** per-pickup coordinates)
- `markers.json` — shared public marker coordinates
- `maps/*.png` — island map images

This is an unofficial fan project. Game artwork belongs to its respective owners. Check permissions and licensing before redistributing assets.

## Coordinate research status (2026-12-05)

Public sources such as the [Wiki Materials list](https://hellokittyislandadventure.wiki.gg/wiki/Resources) provide regional locations and collection limits, but not individual per-pickup normalized map coordinates. [GamesRadar Rubber guide](https://www.gamesradar.com/games/adventure/hello-kitty-island-adventure-rubber/) includes a map image with rubber locations, but that image has not yet been registered to this repository's full Friendship Island map. MapGenie's data was not accessible for verified coordinate export. A geometric alignment of the user-supplied Hachi 2024 map to the site's Friendship Island map screenshot enabled the first seven *approximate* Apple markers. They are explicitly marked as historical and unverified, not precise in-game spawn locations. Many other tiny symbols on the 2024 map were not reliable enough to classify.

## Historical pins and verification

Unverified historical locations are hidden by default. Check **Show unverified 2024 pins** to review them; they are not reliable daily-spawn guarantees. In editor mode, drag a location if needed and use **Confirm in game** to change its local verification flag after direct observation. This confirmation is local only until you export and publish your marker JSON. The Apple locations remain **unverified** in the shared database, pending current-game verification.
