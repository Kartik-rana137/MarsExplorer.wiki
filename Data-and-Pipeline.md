# Data and Pipeline

The planner runs on real measurements from one place on Mars. This page lists each dataset, how the pipeline scripts in `backend/pipeline/` turn it into the small files in `backend/data/`, the format of those files, and how the terrain was checked against what Curiosity itself measured.

The prepared files are in the repository (about 5.4 MB), so nothing needs downloading to run the planner. Run the pipeline only to refresh the data or to change the study area.

## The study area

Curiosity's **boxwork campaign on Mount Sharp**, plus about 1.5 km around it:

```python
# backend/pipeline/common.py
AOI = {"lat_min": -4.850, "lat_max": -4.780, "lon_min": 137.355, "lon_max": 137.420}
```

Boxwork is a network of mineral ridges left where groundwater once flowed through cracks in the rock. Curiosity has studied it since 2025. The science goal set for the crew: *sample boxwork ridges and hollows to learn when and how long groundwater flowed on Mount Sharp.*

Positions use a sphere of radius **3,396,190 m**, the one the USGS/MSL Gale mosaics use.

## Datasets

| Used for | Dataset | From | How it is used |
|---|---|---|---|
| Elevation and slope | [MSL Gale Merged DEM, 1 m, v3](https://astrogeology.usgs.gov/search/map/mars_msl_gale_merged_dem_1m) (from HiRISE stereo images) | USGS Astrogeology / MSL project | Downloaded once by `build_terrain.py` |
| Colour imagery (25 cm) | HiRISE colour mosaic tiles from the [Curiosity location map](https://science.nasa.gov/mission/msl-curiosity/location-map/) | NASA/JPL-Caltech/University of Arizona | Loaded live by the map |
| Regional imagery (6 m) | CTX orthomosaic tiles, same map | NASA/JPL-Caltech/MSSS | Loaded live by the map |
| Place names | Place-name tiles, same map | NASA/JPL-Caltech | Loaded live by the map |
| Rover stops, path, tilt | [Curiosity waypoints](https://mars.nasa.gov/mmgis-maps/MSL/Layers/json/MSL_waypoints.json) and [traverse](https://mars.nasa.gov/mmgis-maps/MSL/Layers/json/MSL_traverse.json) | NASA/JPL-Caltech | Downloaded by `build_rover.py` |
| Weather, sunrise, sunset | [REMS daily weather report](https://mars.nasa.gov/rss/api/?feed=weather&category=msl&feedtype=json) | NASA/JPL-Caltech/CAB (Spain) | Downloaded by `build_weather.py` |
| Radiation | [RAD reduced data records](https://pds-ppi.igpp.ucla.edu/data/MSL-M-RAD-3-RDR-V1.0/) (MSL-M-RAD-3-RDR-V1.0) | NASA PDS Planetary Plasma Interactions node / SwRI | Downloaded by `build_radiation.py` |
| Ground photos | [Curiosity raw images](https://mars.nasa.gov/msl/multimedia/raw-images/) (search service `mars.nasa.gov/api/v1/raw_image_items/`) | NASA/JPL-Caltech (Navcam), NASA/JPL-Caltech/MSSS (Mastcam) | Looked up by the backend on demand; image files load live |
| Mars gravity and air density | [NASA Mars fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/marsfact.html) | NASA NSSDC | Constants in `backend/app/site.py` |

Site names and descriptions come from NASA's Curiosity mission blog and news releases; the links are shown in the map's popups.

## Rebuilding the data

```powershell
backend\.venv\Scripts\python backend\pipeline\build_rover.py      # rover stops, path, study sites
backend\.venv\Scripts\python backend\pipeline\build_weather.py    # daily weather
backend\.venv\Scripts\python backend\pipeline\build_terrain.py    # elevation and slope; downloads about 330 MB
backend\.venv\Scripts\python backend\pipeline\build_radiation.py  # radiation; downloads about 520 MB
backend\.venv\Scripts\python backend\pipeline\build_photos.py     # photos for the named sites
```

Run `build_rover.py` before `build_terrain.py`, which compares the terrain with the rover's records. Raw downloads are cached in `backend/data/cache/` (ignored by git), and every stage can be re-run without downloading again. All downloads go through `http_get` in `common.py`, which retries up to seven times with back-off and checks that byte-range requests return exactly the bytes asked for.

## Terrain

*Script: `build_terrain.py`. Output: `terrain.npz`, `terrain.json`, `overlays/slope.png`.*

The source is a **3.9 GB GeoTIFF** covering all of Curiosity's landing region at 1 m. Only the rows over the study area are needed, so the script downloads just those:

1. **download**: reads the TIFF's header and strip table with a few small HTTP range requests, works out which rows cover the study area (one row per strip, LZW-compressed, 32-bit float), and fetches that block of the file in 8 MB pieces on six threads (about 330 MB). Progress is saved, so an interrupted download resumes.
2. **decode**: decompresses each row (`imagecodecs.lzw_decode`) and crops it to the study area's columns. The mosaic marks missing data as −32,767; that becomes "no data".
3. **grid**: builds the planner grid of 4 m cells:
   - *elevation* = mean of each 4 × 4 block of 1 m samples (missing samples are first filled from their nearest neighbour, so smoothing does not spread gaps; a cell with any missing sample is "no data");
   - *slope*: the 1 m data is smoothed with a **3 m Gaussian** (about the real resolution of stereo elevation), the gradient is taken (correcting for the map projection stretching east–west distances by 1/cos(latitude)), and each cell keeps the **steepest** value inside it;
   - the *slope map* drawn on the map: slope classes at 2 m resolution, as a paletted PNG.
4. **validate**: compares the grid with Curiosity's own records (below).

```
python backend/pipeline/build_terrain.py [download|decode|grid|validate|all]
```

Slope classes on the map:

| Slope | Colour |
|---|---|
| under 15° | transparent (imagery shows through) |
| 15° to 20° | yellow |
| 20° to 25° | orange |
| 25° to 30° | red |
| over 30° | purple |
| no data | grey |

### Checked against the rover

At Curiosity's **263 stops** inside the study area:

| Measure | Result |
|---|---|
| Grid elevation minus the elevation the rover recorded | median −0.06 m, standard deviation 0.3 m |
| Rover's measured tilt | median 8.6°, 90th percentile 14.7°, max 24.0° |
| Grid slope at the same cells | median 9.5°, 90th percentile 14.8°, max 33.1° |
| Correlation of grid slope with rover tilt | 0.53 |

The grid's slopes run slightly steeper than the rover's tilt, as expected: the grid keeps the steepest value in each cell, and the rover's six wheels span more than one cell. The results are stored in `terrain.json` under `validation` and shown in the app's About dialog.

## Rover stops, path and study sites

*Script: `build_rover.py`. Output: `rover.json`.*

- **Stops**: every waypoint in NASA's rover location map: sol, position, elevation, site and drive counters (which identify a stop in Curiosity's own records), odometer and tilt. Each stop also records the sol of the next stop. Only stops inside the study area are kept: 263 stops, sols 4102 to 5073.
- **Study sites**: places where the rover stayed **10 sols or more** (drilling or detailed study). Stays within 30 m of each other count as one site, because the rover shuffles a few metres between neighbouring drill targets. Nine sites; three are named from NASA's mission blog:
  - **Altadena drill site**: Curiosity's first drilled sample in the boxwork region (8 June 2025). This is the default base camp.
  - **Nevado Sajama & Valle de la Luna**: a ridge top and the hollow beside it, drilled as a pair about 10 m apart (November 2025). Default stop 1.
  - **Antofagasta crater & Atacama block**: rim of a 10 m crater, with a drill campaign in the layered rock just above the boxwork (April 2026). Default stop 2.
- **Path**: the driven traverse, thinned to points about 2 m apart and split where it leaves the area or jumps more than 150 m.

## Weather

*Script: `build_weather.py`. Output: `weather.json`.*

Curiosity's REMS daily report: **4,745 sols** with data, from sol 1 (7 August 2012) to sol 4995 (25 August 2026). Stored column by column:

| Column | Meaning |
|---|---|
| `sol`, `date` | Mars day and Earth date |
| `ls` | Solar longitude: the position in the Mars year, 0–360° |
| `air_min_c`, `air_max_c` | Air temperature, °C |
| `ground_min_c`, `ground_max_c` | Ground temperature, °C |
| `pressure_pa` | Air pressure, pascals |
| `uv` | UV level (low to extreme) |
| `sky` | Atmospheric opacity, as reported |
| `sunrise_min`, `sunset_min` | Minutes after local midnight on the Mars clock |

Missing values are `null`; the backend fills them from the nearest sol within five.

## Radiation

*Script: `build_radiation.py`. Output: `radiation.json`.*

Curiosity's Radiation Assessment Detector (RAD) archive has one text file per sol, about **68 MB each**. Two things are taken from it:

- **Background**: the *first* dose reading of every second sol, fetched with a 48 KB range request per file (1 MB if the first reading lies further in). That gives **2,324 readings** from sol 2 (August 2012) to sol 4842 (March 2026). A rolling median over ±20 sols smooths them. Dose is the "E" detector (tissue-equivalent plastic), in micrograys per hour.
- **The storm**: the complete files for sols 4189 to 4194 (18 to 24 May 2024), around the **20 May 2024 solar particle event**, the largest RAD has recorded at the surface. All 605 readings are kept. The quiet first day sets the baseline (5.46 µGy/h); the storm starts when the rate first passes 1.5 × baseline and ends when it last does. The peak is 351 µGy/h, **64 times** the baseline, 54 minutes after onset; the event lasted 44 hours and added **1,747 µGy** above background.

The archive's folder listings are read once to map each sol to its file (`index.json` in the cache).

## Photos

*Backend: `backend/app/photos.py`. Pipeline: `build_photos.py`. Files: `backend/data/photos/<site>_<drive>.json`.*

When someone asks for photos near a point, the backend:

1. ranks Curiosity's stops by distance from the point;
2. for the nearest stop (and up to three more within 150 m if it has none), queries NASA's raw-image service for Navcam and Mastcam images taken from the first sol at that stop through up to two more sols, stopping before the rover moved on;
3. keeps only images taken **at that exact stop** (matching site and drive counters), pointed between 45° down and 20° up (no shots of the rover deck or the sky);
4. picks the sharpest Navcam image in each of the **eight compass directions**, plus up to **four colour Mastcam** images;
5. saves the list as JSON, so the next request is instant.

`build_photos.py` pre-fetches the lists for the nine study sites. The image files themselves always load from NASA's servers.

## Data files at a glance

| File | Size | Contents |
|---|---|---|
| `terrain.npz` | 4.7 MB | `elev` (float32) and `slope` (float16), each 1,038 × 964 cells |
| `terrain.json` | 1 KB | Grid position and cell size, elevation range, sources, slope classes, validation |
| `overlays/slope.png` | 0.35 MB | Slope map at 2 m, paletted with transparency |
| `weather.json` | 0.36 MB | REMS daily record, column by column |
| `radiation.json` | 80 KB | Background record and the May 2024 storm profile |
| `rover.json` | 69 KB | Stops, study sites, driven path, latest position |
| `photos/*.json` | 2 KB each | Photo lists per stop |
