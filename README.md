# Island Adventure Tracker 🌸

Fan-made interactive map and material checklist for **Hello Kitty Island Adventure**.

**Website:** https://leahrocks28.github.io/hkia-interactive-map/

## Current features

- Five map images: Friendship Island, Merry Meadow, Cloud Island, City Town, Crystal Court.
- Zoom and pan (Leaflet).
- Daily material catalog with basic regional hints, searchable editor, draggable markers.
- Collected/uncollected tracking, filters, and daily reset at midnight in `America/Denver`.
- Export/import local marker positions using JSON.
- Shared public marker database in `markers.json`, currently containing 13 **unverified Apple candidate spawn sites** from a 2024 fan map.

## Editing markers

1. Open the website and select the correct island.
2. Select **Enable editor** and a material from the catalog, or enter a custom name.
3. Click on the map to add a marker; drag it to refine its position.
4. Click **Export marker database** to download a backup.
5. To publish verified marker locations for everyone, replace the contents of the root `markers.json` on GitHub with your exported JSON array.

**Important:** Local browser markers are not automatically published to GitHub or synchronized between devices. The first-visit loader uses the shared `markers.json` file, but previously saved local positions take precedence. **Reload shared markers from GitHub** replaces your local marker positions (export first).

## Data accuracy

The material picker includes a starter catalog plus 40 sourced resource-by-region entries from `resource-locations.json`. Some names overlap across islands, and the guide is **not yet exhaustive**. Regional descriptions are broad hints, not confirmed individual spawn coordinates. The icons currently displayed are emoji placeholders, not original in-game assets. 13 Apple candidate locations were extracted from the user-supplied detailed Wiki Apple screenshot on December 5, 2026 and aligned to the full Friendship Island map with separate horizontal and vertical scale corrections. They are stored as `historical-map-unverified`. They are approximate and must be checked in-game; the remaining material coordinates are not yet populated.

Reference: [Official wiki — Materials](https://hellokittyislandadventure.wiki.gg/wiki/Materials) and [Game Mechanics](https://hellokittyislandadventure.wiki.gg/wiki/Game_Mechanics). Materials can accumulate for up to three days. Daily reset is based on the game's Mountain Time clock.

## Repository layout

- `index.html` — complete frontend
- `resource-locations.json` — sourced regional resource guide (40 entries with daily totals; **not** per-pickup coordinates)
- `markers.json` — shared public marker coordinates
- `maps/*.png` — island map images

This is an unofficial fan project. Game artwork belongs to its respective owners. Check permissions and licensing before redistributing assets.

## Coordinate research status (2026-12-05)

Public sources such as the [Wiki Materials list](https://hellokittyislandadventure.wiki.gg/wiki/Resources) provide regional locations and collection limits, but not individual per-pickup normalized map coordinates. [GamesRadar Rubber guide](https://www.gamesradar.com/games/adventure/hello-kitty-island-adventure-rubber/) includes a map image with rubber locations, but that image has not yet been registered to this repository's full Friendship Island map. MapGenie's data was not accessible for verified coordinate export. A geometric alignment of the user-supplied detailed Wiki Apple image to the site's Friendship Island screenshot was used to replace seven incorrect historical points with 13 better-aligned *approximate* candidate sites. They are explicitly marked as historical and unverified, not precise in-game spawn locations. Many other tiny symbols on the 2024 map were not reliable enough to classify.

## Historical pins and verification

Unverified source-map candidate locations are visible by default. Toggle **Show source-map candidate pins** to review them; they are not reliable daily-spawn guarantees. In editor mode, drag a location if needed and use **Confirm in game** to change its local verification flag after direct observation. This confirmation is local only until you export and publish your marker JSON. The 13 Apple locations remain **unverified** in the shared database, pending current-game verification.

## Detailed Wiki Apple image alignment (2026-12-05)

- Source: a 750 × 1286 screenshot of the Apple spawn-map from the game's Wiki supplied by the user.
- Approximate reference mapping to the 813 × 625 screenshot crop of `maps/friendship-island.png`: `x_ref = 564 + 0.26*x_source`, `y_ref = 261 + 0.18*y_source`.
- Normalized pins: `x = x_ref / 813`, `y = 1 - y_ref / 625`.
- 13 candidates added. These denote *possible spawn sites*, not the daily total (the Wiki lists 7/day for Apple).
- Previous `guide2024-apple-*` records are removed from local browser data on the next sync unless individually marked confirmed; those records were based on a misaligned map.
- The regional guide `resource-locations.json` now links to per-material reference pages where found, but other materials have not yet been individually georeferenced.

## Stick screenshot coordinates (2026-12-05)

- **22 Seaside Resort candidate pickup locations** mapped from the first user-supplied Stick image (1128×660 px).
- **17 south Gemstone Mountain candidate pickup locations** mapped from the second user-supplied Stick image (1168×544 px).
- Both screenshots were registered to the 813×625 overview crop of Friendship Island using SIFT feature matches and RANSAC affine alignment. The resulting points were checked visually against the overview.
- 39 candidate sites are available as `wiki-stick-2026-*` records in `markers.json`, tagged `historical-map-unverified`. They are approximate and must not be interpreted as 39 guaranteed daily spawns.
- The prior 13 Apple candidate locations are preserved. Total published candidate pins: 52.
- Stick source detail: screenshots supplied by the user; [Wiki Stick article](https://hellokittyislandadventure.wiki.gg/wiki/Stick).

## Pineapple screenshot alignment (2026-12-05)

- Seven **Pineapple** candidate pickup sites in Seaside Resort added from the user-supplied 1276×732 map image.
- SIFT/RANSAC matching against the earlier 1128×660 Stick Seaside Resort image yielded 1775 inliers and translation about (-90.03, -102.02) px, followed by the previously documented Stick-to-overview affine mapping.
- Pins use IDs `wiki-pineapple-2026-resort-*` and `verification: historical-map-unverified` because image alignment is not direct in-game confirmation.
- Published database now has 59 total candidate pins: 13 Apple, 39 Stick, 7 Pineapple.

## Seashell image alignment (2026-12-05)

- Source: user-supplied annotated Seashell screenshot, 1024 × 947 px, showing underwater pickups in Rainbow Reef.
- Detected 54 high-confidence blue circular pickup symbols from the screenshot. The image contains additional small symbols, but uncertain detections were excluded; this is a partial extraction, not a complete census.
- SIFT/RANSAC alignment against the Seaside Resort Stick image yielded 143 inliers; affine mapping to the overall Friendship Island crop used the existing Stick alignment.
- All 54 points are `historical-map-unverified`, with IDs `wiki-seashell-2026-reef-*`. Their positions are estimates based on a map illustration, not confirmed in-game spawns.
- Published marker database: 13 Apple + 39 Stick + 7 Pineapple + 54 Seashell = **113 total** candidate markers.

## Box Clam (2026-12-05)

- 12 Box Clam candidate pickup locations in Rainbow Reef mapped from the user-supplied annotated 1024 × 876 image.
- SIFT/RANSAC alignment against the previously supplied Seashell map screenshot resulted in 4022 inlier matches, then coordinates were transferred to the full-island overview using the existing alignment matrices.
- Records are `wiki-box-clam-2026-reef-*` with `verification: historical-map-unverified`, because the positions are screenshot-derived rather than confirmed in game.
- Daily quantity is intentionally unspecified in the regional guide until it can be verified.
- Shared marker database now contains 125 total candidate points (13 Apple, 39 Stick, 7 Pineapple, 54 Seashell, 12 Box Clam).

## Trash red-ring map (2026-12-05)

- **24 Trash candidate locations** in Rainbow Reef mapped from the user's 1024×860 annotated screenshot.
- Detected red ring centers with red-color segmentation and circle detection; registered the image against the Seashell screenshot via SIFT/RANSAC (61 affine inliers) and used the existing overview alignment to calculate normalized map coordinates.
- Source-map candidate locations are tagged `historical-map-unverified`, not guaranteed daily spawn sites.
- Trash is **distinct from Seashell**, which remains 54 candidate points.
- Published marker database: 149 candidate pins total (13 Apple, 39 Stick, 7 Pineapple, 54 Seashell, 12 Box Clam, 24 Trash).

## Chocolate Coin (2026-12-05)

- 17 Chocolate Coin candidate locations around the Rainbow Reef sunken ship transcribed from the user-supplied 596×526 annotated map.
- SIFT/RANSAC image registration against the previously supplied Seashell map screenshot produced 186 inlier matches, then the existing overview transformation was used to project the icon locations into the Friendship Island image.
- All records are `wiki-chocolate-coin-2026-reef-*`, marked `historical-map-unverified`, and represent possible collection sites rather than confirmed daily spawns.
- The shared database contains **166 markers** total (13 Apple, 39 Stick, 7 Pineapple, 54 Seashell, 12 Box Clam, 24 Trash, 17 Chocolate Coin).

## Starfish map alignment (2026-12-05)

- 21 **Starfish** candidate pickup sites in Rainbow Reef mapped from the user-supplied 800×854 annotated image.
- SIFT/RANSAC alignment against the previously supplied Seashell map screenshot yielded 2948 inlier matches, then its established alignment through the Stick screenshot to the overall Friendship Island crop was applied.
- Candidate centers were checked visually against the overview. Records `wiki-starfish-2026-reef-*` use `verification: historical-map-unverified`, not guaranteed daily availability.
- Shared marker database now contains **187 candidate markers**: 13 Apple, 39 Stick, 7 Pineapple, 54 Seashell, 12 Box Clam, 24 Trash, 17 Chocolate Coin, 21 Starfish.

## Coral Milk (2026-12-05)

- 20 Coral Milk candidate pickups manually identified in the user-supplied annotated 1024×943 Rainbow Reef image.
- SIFT/RANSAC alignment against the previously supplied Seashell map screenshot gave 238 inlier matches, with an approximately 1.0804× scale; the established Seashell → Stick → Friendship Island overview matrices were applied to normalize the coordinates.
- Coordinates were previewed against the island overview before publication. Entries `wiki-coral-milk-2026-reef-*` remain `historical-map-unverified`, not guaranteed daily spawns.
- The shared marker database now contains **207 candidate pins**: 13 Apple, 39 Stick, 7 Pineapple, 54 Seashell, 12 Box Clam, 24 Trash, 17 Chocolate Coin, 21 Starfish, and 20 Coral Milk.

## Lotus Blossom screenshot alignment (2026-12-05)

- **5 potential Lotus Blossom pickups in Seaside Resort** and **15 in Spooky Swamp** were transcribed from two user-supplied annotated screenshots (1182×612 and 800×1225 pixels).
- Screenshots were independently aligned against the existing Friendship Island overview crop (813×626 pixels) with SIFT/RANSAC full affine transforms, incorporating distinct horizontal and vertical scales. Landmark alignment was inspected using overlays before marker upload.
- 20 published records use IDs `wiki-lotus-blossom-2026-resort-*` and `wiki-lotus-blossom-2026-swamp-*`, with `verification: historical-map-unverified`. They indicate candidate locations and should not be read as a guaranteed daily quantity.
- The marker database now contains **227 candidate pins** across 10 named materials.

## Rubber screenshot alignment (2026-12-05)

- 12 candidate Rubber pickup points in Seaside Resort extracted from the user-supplied 1186×616 annotated image.
- The image was registered against the previously supplied Lotus Blossom Seaside Resort screenshot with 2696 SIFT/RANSAC inlier feature matches. The resulting near-identity transform (approximately -6 px horizontally and +16 px vertically) was composed with the established Lotus-to-Friendship Island overview affine matrix.
- All 12 points were visually checked against the island overview; they remain `historical-map-unverified` candidate spots, not guaranteed spawns each day.
- Candidate marker count: **239** across 11 materials.

## In-game item icons (2026-12-05)

- The site now attempts to show original in-game item icons for the 11 mapped resource types (Stick, Apple, Pineapple, Seashell, Box Clam, Trash, Chocolate Coin, Starfish, Coral Milk, Lotus Blossom, Rubber) in map markers, the materials filter, and the editor picker.
- Icon filenames match the [Official HKIA Wiki Item Icons category](https://hellokittyislandadventure.wiki.gg/wiki/Category:Item_Icons) and use Wiki's `Special:Redirect/file/<filename>` endpoint. Image files are loaded remotely; **they are not bundled in the repository**, and loading depends on the Wiki's availability and hotlink policy.
- If an image fails to load, its familiar emoji placeholder is shown. Browser testing of these remote image endpoints is still needed.
- Game icon artwork belongs to the corresponding rights holders; check redistribution terms before self-hosting any assets.

## Coconut screenshot alignment (2026-12-05)

- **33 Coconut candidate pickup locations** added from three user-supplied annotated maps: 10 in Seaside Resort, 4 in Spooky Swamp, and 19 in Gemstone Mountain. An earlier estimate of 36 was a miscount; 33 distinct visible pins were transcribed and published.
- Screenshots were aligned using SIFT feature matching and RANSAC affine image registration against earlier mapped Stick/Lotus Blossom screenshots. Coordinates were converted to normalized Friendship Island map positions.
- Coconut sites are flagged `historical-map-unverified`, representing approximate candidate pickup locations rather than confirmed daily spawns.
- Coconut now has an in-game item icon loaded from Wiki where available, with emoji fallback.
- Current shared marker database total: **272** candidate pins across 12 material types.

## Sand Dollar detailed maps (2026-12-05)

- Four annotated maps supplied by the user: Seaside Resort (1788×1094), Spooky Swamp (800×1016), Gemstone Mountain (1024×913), and Mount Hothead (800×851).
- **87 approximate candidate pickups** added: 53 Resort, 13 Swamp, 13 Gemstone Mountain and 8 Mount Hothead.
- Resort markers were mainly located via the consistent dark-outline item-pin silhouette; other region markers were manually identified.
- Resort, Swamp and Gemstone Mountain screenshots were matched to previous material screenshots using SIFT + RANSAC and then transformed to normalized Friendship Island coordinates.
- **Mount Hothead** used a more approximate intermediate alignment through the 2024 composite fan map. These eight candidate positions deserve extra manual verification.
- All entries use `wiki-sand-dollar-2026-*` IDs with `verification: historical-map-unverified`. These are potential places to collect, **not** a count of items guaranteed to appear on a given day. Existing pins remain untouched.
- The item icon attempts to load `Sand Dollar.png` from the official Wiki with emoji fallback.
- Updated shared marker count: **359** across 13 named materials.
