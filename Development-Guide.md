# Development Guide

How the repository is laid out, the conventions the code follows, how to test it, and how to extend it. Start with [Getting Started](Getting-Started#run-from-source) to run it, and [Architecture](Architecture) for how the parts fit together.

## Repository layout

```
backend/
  app/            the API and every calculation (see Architecture)
  pipeline/       scripts that build backend/data from NASA sources
  data/           prepared data: terrain grid, weather, radiation, rover stops, photo lists
                  (data/cache/ holds raw downloads and is not in git)
  tests/          test_planner.py
  requirements.txt
frontend/
  src/            the page: main.ts, map.ts, panels.ts, charts.ts, api.ts, types.ts, permalink.ts,
                  format.ts, dom.ts, drive.ts, rover-physics.ts, style.css
  tests/          rover-physics.test.ts
  index.html, vite.config.ts, package.json
desktop/          the Windows and Mac app: launcher.py, mars-eva-planner.spec, icon.png
android/          the Android app: Gradle build, MainActivity.java, android_server.py, smoke-test.sh
.github/          build-apps.yml (builds and checks the apps), annotate.py
docs/             screenshots used by the README and this wiki
```

## Conventions

- **The backend owns the data and the calculations.** The page holds only the plan being edited, and draws what the backend returns. If something needs computing, it belongs in Python. (Drive mode's physics is the one exception, because it must run 120 times a second.)
- **Plain words for the crew.** Everything on screen is written for people with no space background: "Turn back by 16:20", not "EVA abort threshold". Error messages say what is wrong in a sentence. The backend writes these sentences (the verdict, stop problems) so the page can show them as they are.
- **Durations in real minutes, times of day on the Mars clock** (see [Mars time](How-the-Planner-Works#mars-time)). Names say which: `_min`, `_clock`, `_m`, `_deg`.
- **No UI framework.** The page is built with two small helpers in `dom.ts`, `h()` and `svg()`. **Text always goes in as text, never as HTML**; the only HTML strings are fixed markup in map pins.
- **The page's types mirror the API.** When a response changes, update `frontend/src/types.ts` to match.
- **Comments explain why**, in plain sentences; module docstrings explain the model.
- **Keep it simple.** One small dependency list each side; the backend writes its own PNGs rather than pulling in an imaging library.
- **Both package sets.** The backend must work on the desktop's current libraries and on the Android app's older ones (Python 3.10, numpy 1.23, scipy 1.8, pydantic 1; see [Desktop and Android Apps](Desktop-and-Android-Apps#android)). In particular: no pydantic-2-only features (`model_dump`, `field_validator`, `max_length` on lists), no Python syntax newer than 3.10, and no numpy 2-only functions.

## Tests

```powershell
backend\.venv\Scripts\python -m unittest discover -s backend/tests -v   # 27 tests
cd frontend; npm run typecheck                                          # TypeScript
cd frontend; npm test                                                   # 7 drive-mode physics tests (Node.js 23.6+)
```

### Backend (`backend/tests/test_planner.py`)

Most tests build small made-up terrains where the right answer is known; the last group runs on the real site.

| Group | Checks |
|---|---|
| Walking model | Level ground gives the set pace; uphill and steep downhill are slower, gentle downhill faster |
| Flat ground with a wall | Effort on flat ground equals distance; the route goes through the gap in a steep wall, not over it; a looser slope limit allows the straight line; a closed wall makes the far side unreachable; snapping moves a point off the wall; a contour of a flat field lies at the right distance |
| Ramp | Out and back differ on a slope; measuring a path matches the search |
| Helpers | Line simplification keeps corners and drops straight runs; the time limit takes the tighter of life support and daylight |
| Rover specification | The mass is the sum of its parts and carries three crew; Mars gravity and the grip it allows |
| Relief on a ramp | Tile heights match the grid at cell centres; ground outside the grid continues the slope without a step; tiles encode heights that are never negative; the packed grid round-trips within one step; only real tile addresses are served |
| Real site | The default plan is consistent; slower walking takes proportionally longer; a late start gives a turn-back point before the limit; a short storm warning flags exposure; the safe area shrinks with less time; the storm test's time matches the plan; a camp outside the area is rejected; storm dose grows with time outside |

### Frontend (`frontend/tests/rover-physics.test.ts`)

Each drive-mode case runs on Mars and with Earth gravity, so the effect of gravity is checked, not assumed. See [Drive Mode](Drive-Mode#tests). The tests run directly from TypeScript, which is why `rover-physics.ts` avoids TypeScript-only constructs such as enums.

### Checking the whole app

The build workflow (`.github/workflows/build-apps.yml`) runs the backend tests on both package sets and the physics tests, then checks that each packed app starts and plans a walk; see [The build workflow](Desktop-and-Android-Apps#the-build-workflow).

## Extending the project

### Add a walk setting

1. `backend/app/site.py`: add it to `PARAMETERS` as `(default, minimum, maximum, step)`.
2. `backend/app/main.py`: add a field to `Params` with `_range("name")`.
3. Use it where it matters, usually in `mission.py`.
4. `frontend/src/types.ts`: add the name to `ParamName`.
5. `frontend/src/panels.ts`: add its label, hint and number format to `PARAM_TEXT`, and put it in `MAIN_PARAMS` or `SAFETY_PARAMS`.

The page address and route files pick it up automatically: both read the list of settings from `/api/site`. A route file saved before the change will be rejected as missing the new setting, so consider whether `parseRouteFile` in `permalink.ts` should fall back to the default.

### Add a layer to the map

1. Compute the lines in the backend and return them as lists of `[lat, lon]` points in the plan or the site.
2. `frontend/src/map.ts`: add a GeoJSON source and a line layer in `buildStyle`, set its data in `showPlan`, and, if it can be switched off, add it to `LayerName` and `LAYER_IDS`.
3. `frontend/src/panels.ts`: add a row to the Layers key in `buildLayers`.

### Use a different study area

1. `backend/pipeline/common.py`: change `AOI`. The elevation source covers Curiosity's landing region in Gale Crater; elsewhere you need another elevation model and must adapt `build_terrain.py`.
2. `backend/pipeline/build_rover.py`: update `NAMED_SITES`.
3. Run the pipeline again (see [Data and Pipeline](Data-and-Pipeline#rebuilding-the-data)).
4. `backend/app/site.py`: update the description, `DEFAULT_CAMP`, `DEFAULT_STOP_SITES` and the tile layers' bounds and zoom levels.

The grid is about a million cells; Dijkstra over it takes about 0.15 s. A much larger area slows every new camp position and needs more memory.

### Change the rover

Everything about the rover is in `ROVER` and `ROVER_MASS_BUILDUP` in `backend/app/site.py`; the page reads it from `/api/site`. Update `MARS_ROVER` in `frontend/tests/rover-physics.test.ts` to match, and the expected values in those tests if the physics should change.

## Releasing

1. Make sure the tests pass.
2. Push a version tag: `git tag -a v1.1.0 -m "..." && git push origin v1.1.0`.
3. The build workflow publishes the Windows, macOS and Android apps on the [Releases](https://github.com/Kartik-rana137/MarsExplorer/releases) page.
