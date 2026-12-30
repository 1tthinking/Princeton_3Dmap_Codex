# Princeton Walk

**[Play Princeton Walk in your browser](https://1tthinking.github.io/Princeton_3Dmap_Codex/)**

If the site is unavailable, [download the 15 KB browser launcher](https://github.com/1tthinking/Princeton_3Dmap_Codex/raw/main/Princeton-Walk.zip), unzip it and open **Princeton Walk Online.html**. It loads the game directly from this repository and needs an internet connection.

Explore a 3D interpretation of Princeton in autumn. Start at Alexander Hall, walk through Blair Arch or fly above the trees to find Lake Carnegie.

![Alexander Hall in the game](alexander.jpg)

Use a recent desktop browser with WebGL 2 and hardware acceleration. The first visit downloads about 296 MB. The game can reuse unchanged files on the next visit if your browser allows storage.

| Action | Controls |
| --- | --- |
| Go to a spot on foot | Click the ground. Click again to change direction. Drag to look around. |
| Stop a mouse walk | Click Stop, press Escape or take over with W A S D. |
| Move, jump | W A S D, Space |
| Toggle walking or running | Tap Shift. Running is the default. |
| Look and zoom | Drag, scroll |
| Reverse the drag direction | I |
| First or third person | P |
| Fly or return to the ground | F |
| Map and search | M, then / |
| Travel or pin a route | Enter or Shift + Enter |
| Inspect a building from the ground or air | Press V, then click the building. |
| View another side or the roof | Left or Right arrow |
| Orbit, zoom and pan | Drag to orbit, scroll to zoom and right-drag to pan when zoomed in. |
| Return to the same spot | V or Esc |
| Change the light | L |
| Controls or hide interface | C or H |

When you press V, move the pointer over a building to see its name before clicking. If two buildings overlap, press F and choose the roof from above. Use Space to reset a view. Alexander Hall also has eight close studies and a B key comparison with the earlier model.

## Web build

This repository hosts the playable Unity WebGL export. The loader verifies each file before starting. The manual **Publish Princeton Walk** workflow deploys the tested game from the main branch to GitHub Pages. For a local copy, run `python3 -m http.server 8000 --bind 127.0.0.1` in the repository and open [localhost](http://localhost:8000/).

## Map credits

This is an unofficial exploration game. Buildings, landscaping, routes and access are approximate. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The [campus](map/campus.json), [district](map/district.json) and [fixture](map/fixtures.json) extracts and derived map databases are available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

The derived [building envelopes](map/envelopes.json) and [roof measurements](map/rooflines.json) use the same Open Database License. Coordinates are in metres relative to 40.3487° N, 74.6592° W, on a local grid rotated 19.7°.

- Relative building and terrain heights draw on [2015 Delaware Valley Regional Planning Commission LiDAR via NOAA](https://www.fisheries.noaa.gov/inport/item/60138).
- Roof colors, paving and landscaping draw on the State of New Jersey Office of Information Technology, Office of GIS [2025 aerial survey](https://www.nj.gov/njgin/edata/imagery/). NJOGIS has no responsibility for errors in this game.
- Tree locations and heights use estimates derived from Meta and World Resources Institute (WRI), 2026, [High Resolution Canopy Height Maps, version 2](https://registry.opendata.aws/dataforgood-fb-forestsv2/). Source imagery © 2016 [Vantor](https://vantor.com). The [derived tree crowns](map/canopy.json) are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data were cropped to the area, smoothed, sampled for likely crown peaks and spans, and converted to the game's coordinate system.
