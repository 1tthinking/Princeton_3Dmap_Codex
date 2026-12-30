# Princeton Walk

**[Play Princeton Walk in your browser](https://1tthinking.github.io/Princeton_3Dmap_Codex/)**

Explore a 3D interpretation of Princeton in autumn. Start at Alexander Hall, walk through Blair Arch or fly above the trees to find Lake Carnegie.

![Alexander Hall in the game](alexander.jpg)

Use a recent desktop browser with WebGL 2 and hardware acceleration. The first visit downloads about 378 MB. The game can reuse unchanged files on the next visit if your browser allows storage.

| Action | Controls |
| --- | --- |
| Move, jump | W A S D, Space |
| Toggle walking or running | Tap Shift. Running is the default. |
| Look and zoom | Drag, scroll |
| Reverse the drag direction | I |
| First or third person | P |
| Fly or return to the ground | F |
| Map and search | M, then / |
| Travel or pin a route | Enter or Shift + Enter |
| Inspect Alexander Hall | V near the hall |
| Change the light | L |
| Controls or hide interface | C or H |

## Web build

This repository hosts the playable Unity WebGL export. The loader verifies each file before starting. GitHub Pages serves the root of the main branch. For a local copy, run `python3 -m http.server 8000 --bind 127.0.0.1` in the repository and open [localhost](http://localhost:8000/).

## Map credits

This is an unofficial exploration game. Buildings, landscaping, routes and access are approximate. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The [campus](map/campus.json), [district](map/district.json) and [fixture](map/fixtures.json) extracts and derived map databases are available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
