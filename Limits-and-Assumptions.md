# Limits and Assumptions

The planner is careful about what it knows and what it assumes. This page lists both, so its answers can be weighed properly.

## What the terrain cannot show

- **Small obstacles.** Slopes come from 1 m elevation data measured from orbit, whose real resolution is about 3 m. Rocks, ledges and cracks smaller than a few metres are not seen.
- **Soft ground.** Sand and loose dust are not known; all walkable ground is treated alike.
- **Outside the study area** there is no elevation data. The 3D view continues the area's overall tilt there so there is no cliff at the edge, but no route can go there.
- **The 3D view exaggerates heights** 1.5 times so low ridges are easy to see. Distances and walking times are computed on the true heights.

## The walking model

- **Tobler's hiking function** was derived for hikers on Earth. How fast a suited astronaut walks on Mars slopes, in lower gravity but a stiff suit, is uncertain. That is why the walking pace and the slope limit are settings rather than fixed values.
- The route follows the **centres of 4 m cells** in eight directions; real paths would be a little shorter and smoother.
- **Walking is the only activity modelled**: no rests between stops, no carrying samples that slow the crew down. Work at each stop is a fixed time the crew sets.
- The default pace, 0.8 m/s (2.9 km/h), is an assumption for walking in a suit with tools.

## Time and conditions

- **Conditions are a replay of what Curiosity measured on a past sol, not a forecast.** Weather is a daily minimum and maximum only; there is no wind or dust-storm prediction.
- **Sunrise and sunset** are those measured at Curiosity's position; local hills that shade the ground earlier are not modelled.
- **Missing measurements** are filled from the nearest sol within five that has them.
- **Life support** is a single number of hours the crew sets, used at a constant rate, minus a reserve.

## Radiation and storms

- **Background radiation** is one reading every second sol, smoothed over ±20 sols. After the last measured sol (sol 4842, March 2026), the last value is held.
- **Sieverts** are estimated with one mean quality factor, 3.05, measured on the Martian surface.
- **The storm drill uses one recorded event**, the 20 May 2024 solar particle event. Other storms rise and fall differently.
- **Storm dose counts only time outdoors, unshielded.** Shielding inside the shelter is not modelled.
- **The warning time is an assumption** the crew sets: how long they expect between the alarm and the particles arriving.

## Drive mode

- The rover's **mass, power, grip and dimensions are estimates** for a crew of three, scaled from NASA's Space Exploration Vehicle concept; see [Drive Mode](Drive-Mode#the-rover).
- **The ground is treated as firm bedrock everywhere**, with one grip value; no sand, and no rocks smaller than the 4 m grid.
- Its **45 km/h top speed** is faster than pressurised rover concepts plan (10 to 20 km/h), for the game.
- Driving needs a keyboard (or the on-screen pads on a touch screen) and graphics that handle WebGL.

## The apps

- The apps are **not signed**, so Windows and macOS warn the first time they open.
- **Copy link** gives a link that works only on that device while the app is open; share a route file instead.
- The Mac app is for **Apple silicon** only.
- The Android app runs **older versions of numpy and scipy** (the newest with Android builds). Some Android 15 and newer phones use 16 KB memory pages, which these builds may not load on.
- The Android app is a **test build** signed with a development key: fine for installing by hand, not for the Play Store.

## Numbers the planner assumes

| Assumption | Value | Where |
|---|---|---|
| Walking pace on flat ground (default) | 0.8 m/s | `site.py` `PARAMETERS` |
| Steepest walkable ground (default) | 20° | `site.py` |
| Suit life support (default) | 8 h, 60 min kept in reserve | `site.py` |
| Back before sunset by (default) | 60 min | `site.py` |
| Storm warning time (default) | 30 min | `site.py` |
| Work at each stop (default) | 60 min | `site.py` `DEFAULT_WORK_MIN` |
| "Tight" when spare time is under | 20 min | `mission.py` `TIGHT_SPARE_MIN` |
| Tobler steepness and offset | 3.5 and 0.05 | `planner.py` |
| How far a stop may be moved to walkable ground | 40 m (80 m in the storm test) | `planner.py`, `mission.py` |
| Radiation quality factor | 3.05 | `pipeline/build_radiation.py` |
| Mars gravity, air density | 3.73 m/s², 0.016 kg/m³ | `site.py` `MARS` |
| Rover mass | 5,915 kg | `site.py` `ROVER_MASS_BUILDUP` |
| Tyre grip, rolling resistance | 0.6, 0.06 | `site.py` `ROVER` |
