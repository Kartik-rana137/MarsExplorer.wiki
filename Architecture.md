# Architecture

The project is two separate programs with a small HTTP API between them:

- **Backend** (Python, FastAPI, NumPy, SciPy): owns all the data and **every calculation**: route search, time limits, the safe-return area, storm exposure, conditions, photo lookup, and the elevation tiles for the 3D map.
- **Frontend** (TypeScript, Vite, MapLibre GL JS, three.js, no UI framework): holds **only the plan being edited** (base camp, stops, settings, sol), sends it to the backend, and draws what comes back.

The one exception is drive mode, whose physics runs in the page for speed. It still gets the rover's numbers and the elevation grid from the backend.

```mermaid
flowchart LR
  subgraph NASA["NASA and USGS servers"]
    T["Map imagery tiles<br/>(HiRISE, CTX, place names)"]
    P["Raw image service<br/>and photo files"]
    D["DEM, waypoints, REMS, RAD<br/>(pipeline only)"]
  end
  subgraph Backend["Backend (Python, port 8001)"]
    API["main.py<br/>FastAPI endpoints"]
    PL["planner.py<br/>route search"]
    MI["mission.py<br/>plan, verdict, envelope"]
    CO["conditions.py<br/>weather, radiation"]
    RE["relief.py<br/>terrain tiles, grid"]
    PH["photos.py"]
    DATA[("backend/data<br/>terrain, weather,<br/>radiation, rover")]
  end
  subgraph Frontend["Frontend (browser or app window)"]
    MAIN["main.ts<br/>plan state"]
    MAP["map.ts<br/>3D map"]
    PAN["panels.ts, charts.ts"]
    DRV["drive.ts,<br/>rover-physics.ts"]
  end
  D -. build_*.py .-> DATA
  DATA --> PL & CO & RE
  PL --> MI
  CO --> MI
  API --> MI & CO & RE & PH
  PH --> P
  MAIN -- "POST /api/plan" --> API
  MAP -- "terrain tiles" --> API
  DRV -- "heights.bin" --> API
  MAP --> T
  PAN --> P
```

## Backend modules

All in `backend/app/`.

| Module | Responsibility |
|---|---|
| `main.py` | The FastAPI app: request models (validated with pydantic), endpoints, error handling. Loads everything at start-up; serves `frontend/dist` at `/` when it exists. |
| `site.py` | Static description of the mission: map tile layers, default camp and stops, setting ranges, data sources, model notes, and the base rover's specification. |
| `terrain.py` | `Terrain`: the elevation and slope grid, and conversions between cells and latitude/longitude. |
| `planner.py` | `Planner`: walking speed (Tobler), the step graphs, Dijkstra fields with caching, snapping to walkable ground, path measuring, contour lines. |
| `mission.py` | Turns a request into a plan: time limit, route through the stops, timings, turn-back point, storm exposure, safe-return area, verdict. Also the storm test (`build_escape`) and the store of generated overlay images. |
| `conditions.py` | `Conditions`: weather and radiation for a sol, the storm profile and dose integration, long-term series, Mars clock helpers. |
| `relief.py` | `ReliefTiles`: terrain-RGB map tiles for the 3D surface; `height_grid`: the packed grid for drive mode. |
| `photos.py` | `PhotoService`: finds Curiosity's photos from its nearest stop through NASA's raw-image service, with an on-disk cache. |
| `png.py` | A minimal PNG writer (paletted and RGB), so no imaging library is needed. |
| `local_server.py` | Starts the API on a local port in a background thread, for the desktop and Android apps. |

The pipeline (`backend/pipeline/`) shares `png.py` and `photos.py` but is never imported by the running app. See [Data and Pipeline](Data-and-Pipeline).

## Frontend modules

All in `frontend/src/`.

| Module | Responsibility |
|---|---|
| `main.ts` | Wiring: holds the plan, replans 180 ms after the last edit (cancelling a plan still in flight), and hands results to the map and panels. Starts drive mode and the storm test. |
| `api.ts` | Typed calls to the backend; turns error responses into readable messages. `VITE_API_BASE` sets the backend's address. |
| `types.ts` | TypeScript shapes of every API response, mirroring the backend. |
| `map.ts` | `MissionMap`: the MapLibre map, its style (imagery, overlays, lines), markers, menus, layer switches, the Mars scale bar, the 2D/3D button, and handing the map to drive mode. |
| `panels.ts` | The floating panel: verdict card, walk list, sections (walk settings, day on Mars, storm test, route details, share), layers key, photos view, About dialog. |
| `charts.ts` | `LineChart`: small SVG line charts with stop bands, threshold lines, hover and click. |
| `permalink.ts` | Keeping the plan in the page address, and the route file format, both validated against the site's limits. |
| `format.ts` | Mars clock times, durations, distances and number formatting in plain words. |
| `dom.ts` | `h()` and `svg()` element builders (text always goes in as text, never as HTML) and the icon set. |
| `drive.ts` | Drive mode: the 3D rover (three.js), the map layer that draws it, camera, dust, sound, dashboard and controls. Loaded only when first used. |
| `rover-physics.ts` | Drive-mode physics and the decoded elevation grid. No drawing code, so Node can test it directly. |
| `style.css` | All styling, with light and dark themes. |

## What happens when you add a stop

1. You click the ground and choose *Add to my walk*. `map.ts` reports the point to `main.ts`.
2. `main.ts` adds the stop, redraws the stop pins, writes the plan into the page address, and waits 180 ms in case more edits follow.
3. It sends `POST /api/plan` with the whole plan; a plan request still in flight is cancelled. The old result stays on screen, dimmed.
4. The backend:
   1. looks up the conditions for the sol and works out the time limit;
   2. snaps base camp and each stop to walkable ground;
   3. gets the out-field and back-field of base camp (from the cache, or two Dijkstra searches);
   4. traces each leg, measures it, and times the walk;
   5. computes spare time along the route, the turn-back point, storm exposure and the profile for the charts;
   6. traces the rings, storm line and turn-back line, and makes (or reuses) the dimming image;
   7. decides the verdict.
5. The page shows the verdict, redraws the route and lines on the map, and updates the panel and charts.
6. The storm test then sends `POST /api/escape` for the point farthest from shelter.

## How the 3D map is built

MapLibre GL JS draws the map with WebGL. Three things make it show Mars rather than Earth.

### The ground surface

MapLibre builds 3D ground from **terrain-RGB tiles**: ordinary 256 × 256 map tiles whose pixel colours encode a height:

```
height_m = −10000 + (R × 65536 + G × 256 + B) × 0.1
```

The backend makes these tiles on demand from the elevation grid (`GET /api/terrain/{z}/{x}/{y}.png`, zoom 0 to 14; about 5 m per pixel at zoom 14, close to the grid's 4 m cells). Each pixel's height is sampled bilinearly from the grid and stored relative to `base_m`, a level just below the lowest ground served, so it is never negative. Tiles are cached in memory (512 tiles).

Outside the study area there is no elevation data. Instead of a cliff, the ground continues along the area's **overall tilt** (a plane fitted to the grid by least squares), blending into the real edge over about 250 m and followed 3 km out, then held level. This invents no detail; the area outside is also dimmed on the map.

### Mars is smaller than Earth

MapLibre assumes a planet the size of Earth, so every horizontal distance on the map comes out larger than on Mars by Earth's radius over Mars's (6,378 km / 3,396 km = 1.88). To keep slopes true, heights are scaled by the same ratio, and then by **1.5** to make low ridges easier to see:

```
terrain exaggeration = (6,378,137 / 3,396,190) × 1.5 ≈ 2.82
```

The scale bar is drawn by the app itself, using Mars's radius. Walking times and distances are always computed by the backend on the true grid, so the stretch only affects the picture.

### Layers, bottom to top

| Layer | Source |
|---|---|
| Dark background | — |
| CTX regional imagery (6 m) | NASA tiles |
| HiRISE colour imagery (25 cm) | NASA tiles |
| Slope map | `/overlays/slope.png`, one image over the study area |
| Dimming beyond the turn-back line | `/api/overlay/<key>.png`, made for each plan |
| Dimming outside the study area, and its dotted frame | drawn by the page |
| Place names | NASA tiles |
| Curiosity's path, walking-time rings, turn-back line, storm line | GeoJSON lines from the backend |
| Route, the part beyond the storm limit, fastest way back | GeoJSON lines from the backend |
| Pins and labels | HTML markers |

The NASA tiles use TMS row order. The sky above the horizon is a dusty Mars tan with haze where it meets the ground.

## Caching

| What | Where | Kept |
|---|---|---|
| Step graphs | `Planner`, memory | One slope limit (its forward and reversed graphs) |
| Dijkstra fields | `Planner`, memory | The last 24 |
| Dimming overlays | `OverlayStore`, memory | The last 24; an expired one returns 404 ("request the plan again"). Each is keyed by camp cell, slope limit and walk budget, so identical plans share one image |
| Terrain tiles | `ReliefTiles`, memory | 512 tiles; also `Cache-Control: max-age=86400` |
| Packed elevation grid | built once at start-up | Also `Cache-Control: max-age=86400` |
| Photo lists | disk, `data/photos/` (or `MARS_EVA_CACHE_DIR/photos`) | Forever |
| Decoded elevation grid | the page | For the session |

Searches are memory-heavy, so plan and storm-test requests take a lock and run one at a time.

## Safety of the page

- All user text (stop names, file contents) is added to the page as text, never as HTML. Map markers use fixed markup and numbers only.
- Plans read from the page address are pulled back into the allowed ranges; route files are rejected if anything is out of range.
- The backend validates every request (pydantic models with ranges), rejects points outside the study area, and limits a plan to 12 stops.
- The API allows requests from any origin (CORS `*`), because it serves only public data and holds no user accounts.
