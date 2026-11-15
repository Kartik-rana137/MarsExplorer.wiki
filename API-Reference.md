# API Reference

The backend's HTTP API, as served by `backend/app/main.py`. When the backend runs, interactive documentation generated from the code is at **http://localhost:8001/docs** (and the OpenAPI description at `/openapi.json`). The TypeScript shapes of every response are in `frontend/src/types.ts`.

**Conventions**

- Positions are **latitude, longitude in degrees** (planetocentric, east-positive longitude). Lines are lists of `[lat, lon]` points.
- **Durations** are real minutes (`_min`). **Times of day** are Mars local clock times: `"HH:MM"` strings, or minutes after local midnight (`_clock_min`, `sunrise_min`). One clock minute is 1.0275 real minutes.
- Distances are metres (`_m`), slopes degrees (`_deg`), areas km² (`_km2`), doses micrograys (`_ugy`) or microsieverts (`_usv`).
- Errors: a request that cannot be planned returns **422** with `{"detail": "a sentence in plain words"}`. A request that fails validation (a value out of range, a missing field) returns **422** with FastAPI's list of field errors.

| Method | Path | Returns |
|---|---|---|
| GET | [`/api/health`](#get-apihealth) | Liveness, grid size, sol range |
| GET | [`/api/site`](#get-apisite) | Everything the page needs to start |
| GET | [`/api/conditions`](#get-apiconditions) | Weather and radiation on a sol |
| GET | [`/api/conditions/history`](#get-apiconditionshistory) | Long-term series for charts |
| POST | [`/api/plan`](#post-apiplan) | A full plan with verdict |
| POST | [`/api/escape`](#post-apiescape) | Fastest way back from a position (storm test) |
| GET | [`/api/photos`](#get-apiphotos) | Curiosity's photos from its nearest stop |
| GET | [`/api/overlay/{key}.png`](#get-apioverlaykeypng) | The dimming image of a plan |
| GET | [`/api/terrain/{z}/{x}/{y}.png`](#get-apiterrainzxypng) | Terrain-RGB tile for the 3D map |
| GET | [`/api/terrain/heights.bin`](#get-apiterrainheightsbin) | Packed elevation grid for drive mode |
| GET | `/overlays/slope.png` | The slope map image |
| GET | `/` | The built frontend, when `frontend/dist` exists |

---

## GET /api/health

```json
{ "status": "ok", "grid": [1038, 964], "weather_sols": [1, 4995] }
```

`grid` is rows and columns; `weather_sols` the first and latest sol with weather data.

---

## GET /api/site

Everything the page needs to start. Large but static; fetched once.

| Field | Type | Meaning |
|---|---|---|
| `name`, `summary`, `science_goal` | string | Description of the site and the crew's goal |
| `bounds` | `[[south, west], [north, east]]` | The study area |
| `grid` | object | `rows`, `cols`, `cell_m`, `elev_min`, `elev_max` |
| `tiles` | object | Imagery layers `context` (CTX), `basemap` (HiRISE) and `labels`: each with `label`, `url` (with `{z}/{x}/{y}`), `tms`, `min_zoom`, `max_native_zoom`, `bounds`, `attribution` |
| `terrain_tiles` | object | `url`, `max_zoom` (14), `encoding` (`"mapbox"`), `base_m`: heights in tiles are above this level |
| `elevation_grid` | object | Layout of `/api/terrain/heights.bin`: `url`, `rows`, `cols`, `lat_north`, `lon_west`, `cell_deg`, `cell_east_m`, `cell_north_m`, `offset_m`, `step_m` |
| `vehicle` | object | The base rover: `name`, `crew`, `mass_kg`, `mass_buildup` (list of `what`, `kg`, `basis`), `reference`, `gravity_m_s2`, `air_density_kg_m3`, `mars_source`, dimensions, motor, steering, grip and drag figures (see [Drive Mode](Drive-Mode#the-rover)) |
| `slope_layer` | object | `url`, `bounds`, `classes_deg`, `colours`, `method` |
| `validation` | object or null | The terrain-against-rover comparison (see [Data and Pipeline](Data-and-Pipeline#checked-against-the-rover)) |
| `default_camp` | object | `lat`, `lon`, `name`, `note` |
| `default_stops` | list | `name`, `lat`, `lon`, `work_min` |
| `default_work_min` | number | 60 |
| `parameters` | object | For each walk setting: `default`, `min`, `max`, `step` |
| `targets` | list | Curiosity's study sites: `sol`, `until_sol`, `stay_sols`, `lat`, `lon`, `elev`, `name`, `note`, `source` |
| `rover` | object | `path` (lines), `latest` (`sol`, `lat`, `lon`, `odometer_m`), `fetched`, `stops` (`sol`, `lat`, `lon`) |
| `sols` | object | `first`, `latest` |
| `storm` | object or null | The May 2024 storm: `label`, `utc_start`, `baseline_ugy_h`, `peak_ugy_h`, `peak_ratio`, `hours_to_peak`, `duration_h`, `excess_dose_ugy`, `hours`, `dose` |
| `sources` | list | `what`, `kind`, `name`, `by`, `url` for each dataset |
| `model_notes` | list of strings | The method in plain words |

---

## GET /api/conditions

| Query | Type | Default |
|---|---|---|
| `sol` | integer | the latest sol |

The nearest sol in the weather record is used.

| Field | Meaning |
|---|---|
| `sol`, `requested_sol` | The sol used and the one asked for |
| `date` | Earth date |
| `ls`, `season`, `dust_season` | Solar longitude, season (southern hemisphere), and whether Ls ≥ 180 |
| `air_min_c`, `air_max_c`, `ground_min_c`, `ground_max_c` | Temperatures, °C |
| `pressure_pa`, `uv` | Air pressure; UV level |
| `sunrise_min`, `sunset_min`, `sunrise`, `sunset` | Mars clock, as minutes and `"HH:MM"` |
| `daylight_h` | Real hours of daylight |
| `radiation` | `dose_ugy_h`, `dose_usv_h`, `dose_ugy_sol`, `quality_factor`, `extrapolated`, `last_measured_sol`; or null |

Any value may be `null` if Curiosity did not measure it within five sols.

---

## GET /api/conditions/history

Thinned long-term series for the charts:

```json
{
  "weather":   { "sol": [...], "date": [...], "air_min_c": [...], "air_max_c": [...] },
  "radiation": { "sol": [...], "date": [...], "dose_ugy_h": [...], "unit": "micrograys per hour, ..." }
}
```

---

## POST /api/plan

### Request

```json
{
  "camp": { "lat": -4.79985, "lon": 137.38354 },
  "stops": [
    { "name": "Nevado Sajama & Valle de la Luna", "lat": -4.8080317, "lon": 137.3809929, "work_min": 60 },
    { "name": "Antofagasta crater & Atacama block", "lat": -4.8142672, "lon": 137.3817063, "work_min": 60 }
  ],
  "params": { "flat_speed": 0.8, "max_slope": 20, "life_support_h": 8, "reserve_min": 60,
              "start_clock_min": 810, "sunset_buffer_min": 60, "storm_warning_min": 30 },
  "sol": 4995
}
```

| Field | Type | Rules |
|---|---|---|
| `camp` | `{lat, lon}` | Required; inside the study area |
| `stops` | list | 0 to 12 stops, visited in order. `name` (may be empty), `lat`, `lon`, `work_min` (0 to 300, default 60) |
| `params` | object | Optional; each setting optional. Ranges below |
| `sol` | integer or null | Sol whose conditions to use; latest if omitted |

| Setting | Unit | Default | Range |
|---|---|---|---|
| `flat_speed` | m/s | 0.8 | 0.4 to 1.4 |
| `max_slope` | degrees | 20 | 10 to 30 |
| `life_support_h` | hours | 8 | 4 to 10 |
| `reserve_min` | minutes | 60 | 0 to 120 |
| `start_clock_min` | Mars clock minutes after midnight | 810 (13:30) | 360 to 1020 (06:00 to 17:00) |
| `sunset_buffer_min` | minutes | 60 | 0 to 120 |
| `storm_warning_min` | minutes | 30 | 10 to 90 |

### Response

| Field | Meaning |
|---|---|
| `verdict` | `"go"`, `"marginal"`, `"no-go"` or `"none"` (no stops) |
| `verdict_text` | The one-sentence answer |
| `problems` | List of plain-language problems (stops that cannot be reached, no time left) |
| `limit` | `usable_life_support_min`, `daylight_min`, `limit_min`, `limited_by` (`"life support"` or `"daylight"`), `start_clock`, `back_by_clock`, `sunset_clock`, `notes` |
| `conditions` | As from [`/api/conditions`](#get-apiconditions) |
| `camp` | Where camp was placed: `lat`, `lon`, `snapped_m` (how far it was moved to walkable ground), `elev_m`, `slope_deg` |
| `stops` | One report per requested stop (see below) |
| `route` | The walk (see below), or `null` if no stop could be planned |
| `envelope` | The safe-return area (see below) |

**Each stop report**: `name`, `lat`, `lon`, `work_min`, `ok`, `problem` (a sentence, or null). When `ok`: `snapped_m`, `elev_m`, `slope_deg`, `return_min` (walk back to camp from here), `arrive_min`, `arrive_clock`, `depart_min`, `leave_by_min`, `leave_by_clock`, `spare_min`.

**`route`**

| Field | Meaning |
|---|---|
| `line` | The whole walk as one line (smoothed for drawing) |
| `legs` | Per leg: `from`, `to`, `dist_m`, `walk_min`, `ascent_m`, `descent_m`, `max_slope_deg` |
| `totals` | `dist_m`, `walk_min`, `work_min`, `eva_min` (time outside), `ascent_m`, `descent_m`, `max_slope_deg`, `farthest_return_min`, `min_spare_min`, `finish_clock`, `dose_ugy`, `dose_usv` |
| `profile` | Up to about 700 samples along the walk, as parallel lists: `lat`, `lon`, `dist_m`, `elapsed_min`, `elev_m`, `return_min`, `spare_min`. Stop arrivals and departures are always included. |
| `turn_back` | `null`, or the first moment the walk becomes unsafe: `lat`, `lon`, `elapsed_min`, `clock`, `dist_m`, `at_stop` (the stop's name if it happens while working there) |
| `storm` | `warning_min`, `beyond_min` (time spent farther from shelter than the warning allows), `beyond_share`, `beyond_lines` |

**`envelope`**

| Field | Meaning |
|---|---|
| `bounds` | Where to lay the overlay image |
| `rings` | Walking-time rings: list of `minutes` and `lines` |
| `storm_line` | `minutes` and `lines` at the storm warning time |
| `storm_safe_km2` | Area within the storm warning time of camp |
| `reachable_km2` | Area that can be walked to and from at all |
| `walk_budget_min` | Time limit minus all planned work |
| `work_min` | Total planned work |
| `turn_back_line` | Lines: the edge of the area a direct round trip fits in the walk budget |
| `inside_km2` | Area inside the turn-back line |
| `covers_all_reachable` | True if the whole reachable area is inside it |
| `overlay_url` | `/api/overlay/<key>.png`: the dimming image |

How these are computed: [How the Planner Works](How-the-Planner-Works).

### Errors

| Status | When | Example `detail` |
|---|---|---|
| 422 | Camp cannot be placed | `"Base camp: point is outside the study area"`, `"Base camp: no walkable ground nearby (too steep)"` |
| 422 | More than 12 stops | `"Plan at most 12 stops at a time."` |
| 422 | A value out of range | FastAPI's list of field errors |

A stop that cannot be placed is not an error: it comes back with `ok: false` and a `problem`, and the verdict is *Not safe*.

---

## POST /api/escape

The storm test: the fastest way back to camp from a position.

```json
{
  "camp": { "lat": -4.79985, "lon": 137.38354 },
  "position": { "lat": -4.8142672, "lon": 137.3817063 },
  "params": { "storm_warning_min": 30 }
}
```

`params` takes the same settings as a plan; `max_slope`, `flat_speed` and `storm_warning_min` are the ones used. The position is moved to walkable ground within 80 m.

| Field | Meaning |
|---|---|
| `line` | The way back |
| `return_min`, `dist_m` | Walking time and distance back |
| `warning_min` | The warning time used |
| `late_min` | How long after the particles arrive the crew is still outside (0 if in time) |
| `in_time` | True if they reach shelter within the warning |
| `storm_dose_ugy` | Dose picked up outdoors in those late minutes, in a storm like 20 May 2024 |
| `storm_label` | Which storm the dose is based on |
| `sheltered_dose_note` | Reminder that the dose is for an unshielded person outdoors |

422 if there is no walkable way back.

---

## GET /api/photos

| Query | Type |
|---|---|
| `lat`, `lon` | number |

```json
{
  "stop": { "sol": 4102, "lat": -4.7801177, "lon": 137.4073539, "elev": -3730.01, "site": 106, "drive": 660 },
  "distance_m": 12,
  "photos": [
    { "url": "https://mars.nasa.gov/msl-raw-images/...JPG", "camera": "Navcam", "sol": 4102,
      "azimuth": 49, "elevation": -30, "compass": "NE", "taken_utc": "2024-02-19T21:20:55.000Z" }
  ],
  "error": null
}
```

`error` is a sentence when NASA's image service could not be reached; `photos` is then empty. The first request for a stop can take several seconds (it queries NASA); later ones come from the cache.

---

## GET /api/overlay/{key}.png

The dimming image named in a plan's `envelope.overlay_url`: a paletted PNG, one pixel per grid cell, transparent inside the turn-back line and a dark veil outside. Kept in memory for the last 24 plans; **404** after that.

---

## GET /api/terrain/{z}/{x}/{y}.png

A 256 × 256 **terrain-RGB** tile (XYZ row order) for MapLibre's 3D ground, zoom 0 to 14:

```
height above base_m = −10000 + (R × 65536 + G × 256 + B) × 0.1   metres
```

`base_m` is in `/api/site` under `terrain_tiles`. Outside the study area the ground follows the area's overall tilt. **404** for addresses outside the zoom range or the tile grid. Cached for a day.

---

## GET /api/terrain/heights.bin

The whole elevation grid for drive mode's physics, about **1.7 MB**:

- sent with `Content-Encoding: gzip` (a browser unpacks it automatically);
- unsigned 16-bit integers, little-endian, `rows × cols` values, row 0 at the north;
- `height_m = offset_m + value × step_m`, with the layout in `/api/site` under `elevation_grid`.
