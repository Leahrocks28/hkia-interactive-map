# Island Adventure Tracker 🌸

Fan-made interactive map and material checklist for **Hello Kitty Island Adventure**.

**Website:** https://leahrocks28.github.io/hkia-interactive-map/

## Current features

- Five map images: Friendship Island, Merry Meadow, Cloud Island, City Town, Crystal Court.
- Zoom and pan (Leaflet).
- Daily material catalog with basic regional hints, searchable editor, draggable markers.
- Collected/uncollected tracking, filters, and daily reset at midnight in `America/Denver`.
- Export/import local marker positions using JSON.
- Shared public marker database in `markers.json` (currently empty, pending verified coordinates).

## Editing markers

1. Open the website and select the correct island.
2. Select **Enable editor** and a material from the catalog, or enter a custom name.
3. Click on the map to add a marker; drag it to refine its position.
4. Click **Export marker database** to download a backup.
5. To publish verified marker locations for everyone, replace the contents of the root `markers.json` on GitHub with your exported JSON array.

**Important:** Local browser markers are not automatically published to GitHub or synchronized between devices. The first-visit loader uses the shared `markers.json` file, but previously saved local positions take precedence. **Reload shared markers from GitHub** replaces your local marker positions (export first).

## Data accuracy

The material picker is a *starter catalog* of 18 likely collectible materials, **not yet an exhaustive list**. Regional descriptions are broad hints, not confirmed individual spawn coordinates. The icons currently displayed are emoji placeholders, not original in-game assets. No coordinates have been fabricated: the shared `markers.json` is currently `[]`.

Reference: [Official wiki — Materials](https://hellokittyislandadventure.wiki.gg/wiki/Materials) and [Game Mechanics](https://hellokittyislandadventure.wiki.gg/wiki/Game_Mechanics). Materials can accumulate for up to three days. Daily reset is based on the game's Mountain Time clock.

## Repository layout

- `index.html` — complete frontend
- `markers.json` — shared public marker coordinates
- `maps/*.png` — island map images

This is an unofficial fan project. Game artwork belongs to its respective owners. Check permissions and licensing before redistributing assets.
