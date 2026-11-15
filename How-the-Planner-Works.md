# How the Planner Works

This page explains every step from "the crew clicked a stop" to the verdict, with the formulas and constants the code uses. Every number here is computed by the Python backend (`backend/app/`), never by the page.

**On this page:** [The terrain grid](#the-terrain-grid) · [Walking speed](#walking-speed) · [Route search](#route-search) · [Mars time](#mars-time) · [The time limit](#the-time-limit) · [Timing the walk](#timing-the-walk) · [The turn-back point](#the-turn-back-point) · [The verdict](#the-verdict) · [The safe-return area](#the-safe-return-area) · [Storm exposure and the storm test](#storm-exposure-and-the-storm-test) · [Conditions on a sol](#conditions-on-a-sol) · [Radiation dose](#radiation-dose) · [Worked example](#worked-example)

## The terrain grid

*Code: `terrain.py`; data built by `pipeline/build_terrain.py` (see [Data and Pipeline](Data-and-Pipeline#terrain)).*

The study area is a grid of **964 × 1,038 cells**, each **4 m** square (3.99 m east–west at this latitude): about 3.8 km by 4.2 km around Curiosity's boxwork sites, from latitude 4.780° S to 4.850° S and longitude 137.355° E to 137.420° E. Elevation ranges from −4,031 m to −3,098 m (heights on Mars are measured from a reference surface, so they are negative here).

Each cell holds:

- **elevation**: the mean of the sixteen 1 m elevation samples inside it;
- **slope**: the *steepest* slope inside it, from the 1 m elevation data smoothed with a 3 m Gaussian (about the real resolution of elevation measured from orbital stereo images). Taking the steepest value, not the average, is the cautious choice: one steep metre makes the whole cell steep.

Row 0 is the northern edge and column 0 the western edge. A cell is addressed by a flat index, `row × cols + col`, which the code calls a **node**.

## Walking speed

*Code: `planner.py`, `relative_speed()`.*

The crew sets a **pace on flat ground** (default 0.8 m/s, or 2.9 km/h). Slopes change it by **Tobler's hiking function**, a long-established fit to how fast people walk on hills:

```
relative speed(grade) = exp(−3.5 × |grade + 0.05|) / exp(−3.5 × 0.05)
```

`grade` is rise over run along the direction of travel. The function is divided by its value on level ground, so that level ground gives exactly the crew's pace. Walking is fastest on a gentle downhill (grade −0.05, about −3°), and uphill and downhill are not symmetrical:

| Ground | Slope | Speed relative to flat | At 0.8 m/s pace |
|---|---|---|---|
| Steep downhill | −20° | × 0.40 | 1.1 km/h |
| Downhill | −10° | × 0.77 | 2.2 km/h |
| Gentle downhill | −3° | × 1.19 (fastest) | 3.4 km/h |
| Flat | 0° | × 1.00 | 2.9 km/h |
| Uphill | +10° | × 0.54 | 1.6 km/h |
| Steep uphill | +20° | × 0.28 | 0.8 km/h |

### Effort

Every search result is stored as **effort**: the distance on level ground that would take the same time.

```
effort of a step = run / relative speed(rise / run)          (metres)
time             = effort / pace on flat ground              (seconds)
```

Because effort does not depend on the pace, changing the walking pace in the settings needs no new search: every time is simply rescaled.

## Route search

*Code: `planner.py`, `Planner`.*

### Off-limits ground

A cell can be entered only if it has elevation data and its slope is **at most the crew's slope limit** (default 20°). Everything else is no-go.

### The graph

Each walkable cell is joined to its **eight neighbours**. A step's weight is its effort, using the run (4 m straight, about 5.65 m diagonally) and the rise between the two cells' elevations. Two rules keep the route honest:

- both cells must be walkable;
- a **diagonal step may not cut past a no-go corner**: both cells beside the diagonal must be walkable too.

The graph is stored as a sparse matrix (`scipy.sparse.csr_matrix`) of about a million nodes.

### Out and back are different searches

Because uphill and downhill speeds differ, walking from A to B does not take as long as walking from B to A. The planner builds two graphs per slope limit:

- the **forward graph**, for walking away from a point;
- the **reversed graph**, where every step's rise is flipped. A search over it *from* base camp gives the effort of walking from every cell *back to* base camp.

### Dijkstra fields

The search is **Dijkstra's shortest-path algorithm** (`scipy.sparse.csgraph.dijkstra`), run from one cell to every cell in the area. One search takes about 0.15 seconds. Its result is a **field**: the least effort to reach every cell, plus a search tree to trace the route back.

For each plan the backend needs:

| Field | From | Gives |
|---|---|---|
| Out-field | base camp, forward graph | effort from camp to every cell, and the route to the first stop |
| Back-field | base camp, reversed graph | effort from every cell back to camp: return times, the storm line, the rings, and the route home from the last stop |
| One forward field per middle stop | that stop | the route to the next stop |

Fields are cached (the last 24), keyed by slope limit, cell and direction, so changing a stay time, the pace or the sol does not search again. Graphs are cached for one slope limit at a time. Searches use a lot of memory, so they run one at a time behind a lock.

### Snapping

A camp or stop placed on no-go ground is moved to the nearest walkable cell **within 40 m** (80 m for the storm test's position). If there is none, the stop is reported as *no walkable ground nearby (too steep)*. A stop on walkable ground that the searches cannot reach is reported as *can't be reached on foot: the ground around it is too steep*. A camp that cannot be placed stops the whole plan with an error.

### The route

The walk goes **base camp → stop 1 → stop 2 → … → base camp**, in the order the crew set. Stops that could not be placed are skipped and listed as problems. Each leg is traced back through its search tree, then measured cell by cell for distance, time, climb and descent.

For drawing, the route's staircase look (it moves between cell centres) is softened with a short moving average (weights 1, 2, 3, 2, 1). The ends stay exactly in place, and timings always use the unsmoothed cells.

## Mars time

*Code: `conditions.py`, `mission.py`.*

A Martian day (**sol**) lasts 88,775 seconds, 24 h 39 min 35 s. The planner uses the **Mars local clock**, which divides a sol into 24 "hours" of 60 "minutes", as Curiosity's sunrise and sunset times do. One clock minute is **1.0275 real minutes**.

- All **durations** (walking time, suit supply, spare time) are real minutes.
- All **times of day** (leave at, arrive at, sunset) are Mars clock times.
- Converting a duration to a clock offset divides by 1.0275.

## The time limit

*Code: `mission.py`, `time_limit()`.*

The crew may be outside for the **tighter** of two limits:

```
life support = suit hours × 60 − reserve                              (real minutes)
daylight     = (sunset − start time) × 1.0275 − sunset margin         (real minutes)
limit        = the smaller of the two
```

Sunset is the time Curiosity measured on the chosen sol. The planner also reports which limit applies ("before dark" or "before the suit runs low"), the clock time the crew must be back by, and a note if the walk starts before sunrise. With the defaults (8 h suit, 60 min reserve), life support allows 420 minutes; whether daylight is tighter depends on the start time and the sol.

## Timing the walk

*Code: `mission.py`, `build_plan()`.*

Walking along the route, the planner keeps a running clock: walking time from the efforts, plus the stay time at each stop. Then, at **every cell along the route**, it works out:

```
return time = back-field effort at that cell / pace                  (time to walk straight back to camp)
spare time  = limit − time elapsed so far − return time
```

Spare time is how long the crew could still dawdle at that moment and get back in time by walking straight home. From it come:

- **Leave by** for each stop: `limit − return time from the stop`. The latest the crew can leave the stop.
- **Spare at the stop**: leave-by minus the planned departure.
- **Least spare time**: the smallest spare time anywhere on the walk. It decides the verdict.

## The turn-back point

If spare time goes below zero anywhere, the plan has a **turn-back point**: the first moment after which walking straight back would break the limit. The planner finds the first route cell with negative spare time and interpolates between it and the cell before, to report a position, a clock time and a distance into the walk. If that moment falls while the crew is working at a stop, it says so ("while working at Antofagasta crater").

The map marks the point, and the verdict names it: "Turn back by 16:20 (1.2 km into the walk)".

## The verdict

*Code: `mission.py`, end of `build_plan()`.*

The first sentence a non-expert reads. The rules, in order:

| Condition | Verdict | Sentence |
|---|---|---|
| Any stop cannot be placed or reached, or there is no time at all (the suit reserve uses it up, or the walk starts too late) | **Not safe** | The first problem |
| No stops yet | **No route yet** | "Click the map to add a place to visit." |
| A turn-back point exists | **Not safe** | "This walk is *X* too long to be back before dark. Turn back by *time* (*where*)." |
| Least spare time under **20 minutes** | **Tight** | "Possible, but only *X* to spare. Back at base camp by *time*." |
| Otherwise | **Safe to go** | "Back at base camp by *time*, with *X* to spare before dark." |

## The safe-return area

*Code: `mission.py`, `build_envelope()`.*

Besides the route itself, the planner draws how far the crew could go in any direction. All of these come from the out-field and back-field of base camp, so they cost no extra search.

| Map element | Definition |
|---|---|
| **Walking-time rings** (15, 30 and 60 min) | Contour lines of the back-field: from anywhere on the 30-minute ring, walking back takes 30 minutes. A ring equal to the storm warning time is left out, because the storm line is drawn there. |
| **Storm line** | The contour of the back-field at the storm warning time (default 30 min). |
| **Turn-back line** | The contour of *out-effort + back-effort* (a direct round trip to that cell) at the **walk budget** = time limit − total planned work time. Inside it, the crew could walk there and straight back, and still do all the planned work, inside the limit. |
| **Dimmed ground** | Every cell outside the turn-back line, as a transparent image laid over the map (cached and served at `/api/overlay/<key>.png`). |

Contour lines are traced with **contourpy** on the grid, pieces shorter than 60 m are dropped, and each line is simplified (Douglas–Peucker, tolerance 0.4 cell) before being sent. The plan also reports the area reachable at all, the area inside the turn-back line, and the area within the storm warning time, in km².

## Storm exposure and the storm test

*Code: `mission.py`, `build_plan()` and `build_escape()`; `conditions.py`.*

A solar particle event can raise the radiation dose rate at the surface tens of times within an hour. A crew's protection is to reach shelter (their pressurised rover) before the particles arrive. The crew sets how much warning they expect (default 30 minutes).

**Exposure on the planned walk.** Every route cell whose return time is longer than the warning time is "beyond the storm limit". The planner adds up the time spent there and draws those parts of the route in pink.

**The storm test** (`POST /api/escape`) takes a position on the route and returns:

- the fastest way back to camp (traced through the back-field), its distance and walking time;
- `late = max(0, return time − warning time)`: how long the crew would still be outside after the particles arrive;
- the **dose they would pick up** in those late minutes, integrated over the dose-rate profile Curiosity's RAD detector recorded from the onset of the **20 May 2024** storm. The figure is for an unshielded person outdoors; time inside shelter is not counted.

## Conditions on a sol

*Code: `conditions.py`.*

For a requested sol, the planner takes the nearest sol in Curiosity's weather record. Because the record has gaps, each value (temperature, pressure, sunrise, sunset, UV) comes from that sol or, if missing there, the nearest sol **within five** that has it. It also reports:

- **daylight hours**: sunset minus sunrise, converted to real hours;
- **season**, from the solar longitude Ls. Gale Crater is just south of the equator, so seasons follow the southern hemisphere: Ls 0–90 autumn, 90–180 winter, 180–270 spring, 270–360 summer;
- **dust-storm season**: Ls 180 or more, the half of the Mars year when large dust storms happen.

## Radiation dose

**Background dose rate** comes from Curiosity's RAD detector: one reading every second sol, smoothed with a rolling median over ±20 sols, then interpolated at the chosen sol. After the last measured sol, the last value is held (reported as extrapolated).

```
walk dose (µGy) = background rate (µGy/h) × hours outside
dose equivalent (µSv) = walk dose × 3.05
```

3.05 is the mean radiation quality factor measured on the Martian surface (Hassler et al. 2014, *Science* 343). The route panel compares the result with days of natural radiation on Earth.

What the record shows: the background rate follows the solar cycle, about 8.5 µGy/h in 2012, 13 µGy/h at solar minimum in 2020 (a quiet Sun shields the planets less from cosmic rays), and about 6 µGy/h in 2024 to 2026. In the 20 May 2024 storm the dose rate rose from 5.5 to 351 µGy/h, 64 times, within 54 minutes; over 44 hours the event added about 1.7 mGy, as much as 13 sols of normal background.

## Worked example

The default plan, with the data in the repository (latest sol 4995):

- **Base camp** at Curiosity's Altadena drill site; stops at *Nevado Sajama & Valle de la Luna* and *Antofagasta crater & Atacama block*, 60 minutes each.
- **Route**: 548 m (15 min) to the first stop, 384 m (11 min) to the second, 896 m (20 min) back: 1.83 km, 46 minutes of walking, steepest ground 18.5°.
- **Time outside**: 2 h 46 min, leaving at 13:30 and back at 16:12.
- **Limit**: daylight; the crew must be back by 17:53, so the least spare time is 1 h 44 min.
- **Verdict**: *Safe to go* — "Back at base camp by 16:12, with 1 h 44 min to spare before dark."
- **Storm test** from the second stop: 896 m, 19.7 minutes back to camp, inside the 30-minute warning.
