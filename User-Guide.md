# User Guide

The screen is laid out like a consumer maps app: a full-screen **3D map**, one floating **panel** on the left, and a row of **chips** (shortcut buttons) across the top of the map. The panel shows only what is needed to decide. Everything else opens on request.

On a phone (narrower than 760 px) the panel becomes a sheet below the map instead of floating over it. The arrow tab beside the panel hides it, to give the map the whole screen.

## The map

The map shows NASA's imagery draped over the real shape of the ground, built from 1 m elevation data. Heights are drawn **1.5 times taller than life** so that low ridges are easy to see; distances and walking times are not affected.

| To | Do this |
|---|---|
| Move | Drag |
| Zoom | Scroll, or the + and − buttons |
| Tilt and turn | Right-drag, or hold Ctrl and drag; the compass button resets north |
| Look straight down | The **2D** button (bottom right); press **3D** to tilt again |

The scale bar uses the radius of Mars (the map library's own scale bar would assume Earth). Outside the study area there is no elevation data, so that ground is dimmed and a dotted frame marks the edge.

### Clicking on the map

- **Click the ground** to open a small menu: *Add to my walk*, *Move base camp here*, or *See photos near here*. It also shows the point's coordinates.
- **Base camp** is the white pin with a shelter symbol. Drag it to move camp, or click it for *Drive the rover in 3D*.
- **Stops** are the numbered blue pins. Drag one to move it, or click it for *See photos from here* and *Remove this stop*.
- **Curiosity's study sites** are the small ◇ diamonds along its path. Click one to read what Curiosity did there and to *Add to my walk*.

Every change replans the walk at once. The last result stays on screen, dimmed, until the new one arrives.

## The verdict

The coloured card at the top of the panel is the answer, in one sentence:

| Card | Meaning | Example |
|---|---|---|
| ✓ **Safe to go** (green) | The walk fits, with at least 20 minutes to spare at every moment | "Back at base camp by 16:12, with 1 h 44 min to spare before dark." |
| **Tight** (amber) | It fits, but with less than 20 minutes to spare at some point | "Possible, but only 12 min to spare. Back at base camp by 17:41." |
| ✕ **Not safe** (red) | The walk is too long, or a stop cannot be reached | "This walk is 35 min too long to be back before dark. Turn back by 16:20 (1.2 km into the walk)." |
| **No route yet** | There are no stops | "Click the map to add a place to visit." |

"Before dark" or "before the suit runs low" says which limit is the tighter one. How the verdict is decided is explained in [How the Planner Works](How-the-Planner-Works#the-verdict).

## The walk

Below the verdict, the walk reads like a list of directions:

- **Total time and distance**: the whole walk, with the time spent walking, the time at stops, and the least spare time at any moment.
- **Base camp**, with the time the crew leaves (Mars local time).
- **Each leg** between stops: walking time and distance.
- **Each stop**, numbered as on the map, with the arrival time and a **"Leave by"** time: the latest the crew can leave that stop and still get back in time. Under each stop:
  - **Stay**: how long the crew works there (0 to 300 minutes; 60 by default).
  - 📷 opens Curiosity's photos from the nearest place it stood.
  - ↑ and ↓ change the order of the stops; ✕ removes the stop.
- **Back at base camp**, with the arrival time and the latest safe time.

A stop that cannot be planned shows the reason in red: for example *no walkable ground nearby (too steep)*, or *can't be reached on foot: the ground around it is too steep*. A stop placed on steep ground is moved to the nearest walkable spot within 40 m.

Up to 12 stops can be planned at once.

## Sections that open on request

### Walk settings

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Leave base camp at | 13:30 | 06:00 to 17:00 | Mars local time when the walk starts |
| Walking pace on flat ground | 0.8 m/s (2.9 km/h) | 0.4 to 1.4 m/s | In a spacesuit, carrying tools. Hills change it: see [the walking model](How-the-Planner-Works#walking-speed) |
| Suit air and power | 8 h | 4 to 10 h | Life support capacity |
| *Safety margins:* | | | |
| Steepest ground allowed | 20° | 10° to 30° | Steeper ground is off limits |
| Suit supply kept in reserve | 60 min | 0 to 120 min | Never planned to be used |
| Be back before sunset by | 60 min | 0 to 120 min | Margin before dark |
| Storm warning time | 30 min | 10 to 90 min | How long the crew has to reach shelter after a solar storm alarm |

### Day on Mars

Pick a Martian day (**sol**) from Curiosity's mission with the slider, from sol 1 (August 2012) to the latest in the data, or with a preset: **Latest**, **Quiet Sun, 2020** (sol 2700, when background radiation was highest) or **Solar storm, May 2024** (sol 4190). The planner then uses what Curiosity measured on that sol:

- sunrise and sunset, which set the daylight limit;
- air and ground temperature, air pressure and ultraviolet level;
- the season (Gale Crater follows the southern hemisphere) and whether it is dust-storm season;
- the background radiation dose rate.

Under *More about this day*, a chart shows the radiation dose rate at the surface over the years, across the solar cycle. **Click the chart to pick that day.** If a measurement is missing on the chosen sol, the nearest sol within five that has one is used.

### Solar storm test

This answers: *if a solar storm alarm sounded now, could the crew reach shelter in time?*

- A chart shows the **20 May 2024 solar particle event** as Curiosity's radiation detector recorded it: the dose rate rose 64-fold within an hour.
- **Choose where the crew is** when the alarm goes off with the *Alarm goes off at* slider, or by clicking the route charts. The test starts at the point farthest from shelter.
- The answer: **✓ Safe in shelter in time** or **✕ Caught outside**, with the walking time back, and the radiation dose the crew would pick up outside in a storm like May 2024.
- On the map, the fastest way back is drawn as a dashed green line, and the crew's position as a marker.

The section also reports how much of the walk is spent beyond the **storm limit** (farther from shelter than the warning time allows). That part of the route is drawn in pink on the map.

### Route details

- **The limit**: how long the crew may be outside, and whether daylight or life support sets it.
- **Radiation picked up** on the whole walk, in microsieverts, compared with days of natural radiation on Earth.
- **Three charts along the walk**: elevation, walking time back to camp (with the storm warning time marked), and spare time (with "out of time" marked). Stops are shaded and numbered. **Move over a chart** to see that moment on the map; **click** to place the crew there for the storm test.
- **A table of legs**: distance, walking time, climb and descent, and the steepest slope on each.

### Share or load route

- **Copy link**: copies the page address. It holds the whole plan (camp, stops, settings and sol) after the `#`, so opening it restores the plan. Any value outside the allowed ranges is pulled back into range.
- **Save route file**: downloads the plan as `mars-eva-route-sol-<sol>.json`.
- **Load route file**: replaces the current plan with one from a route file. The file is checked strictly; anything out of range is rejected with a message saying what.

The route file format:

```json
{
  "format": "mars-eva-planner-route",
  "version": 1,
  "plan": {
    "camp": { "lat": -4.79985, "lon": 137.38354 },
    "stops": [{ "name": "Nevado Sajama & Valle de la Luna", "lat": -4.808032, "lon": 137.380993, "work_min": 60 }],
    "params": { "flat_speed": 0.8, "max_slope": 20, "life_support_h": 8, "reserve_min": 60,
                "start_clock_min": 810, "sunset_buffer_min": 60, "storm_warning_min": 30 },
    "sol": 4995
  }
}
```

`start_clock_min` is minutes after local midnight on the Mars clock (810 is 13:30).

## Layers

The **Layers** button (top right of the map) lists what is drawn and lets you switch layers on and off:

| Layer | Drawn as | Default |
|---|---|---|
| Your route | Blue line with a white edge | Always shown |
| Turn-back line | Cyan line; ground beyond it is dimmed | On |
| Storm limit | Pink dashed line; past it, shelter is more than the warning time away | On |
| Steep ground | Yellow (over 15°) through orange and red to purple (over 30°) | On |
| Curiosity's path and sites | Dotted pale line and ◇ diamonds | On |
| Walking-time rings | Pale blue lines at 15, 30 and 60 minutes from camp | Off |
| Place names | NASA's place-name labels | Off |
| Fastest way back in a storm | Green dashed line | Shown after using the storm test |

## Photos of a place

*See photos from here* switches the panel to the photos Curiosity took from the place it stopped nearest that point. If that stop has no usable photos, up to three more stops within 150 m are tried. Each photo is labelled with the compass direction the camera faced and the sol it was taken. Navcam photos give a black-and-white view in up to eight directions; up to four Mastcam photos add colour. Click a photo to open it full size. *Back to your walk* returns to the plan.

## Drive the rover

The **Drive the rover** chip (or base camp's menu) puts the crew's rover on the ground in 3D. Drive it with W, A, S and D, then press Enter to park it where base camp should be; the walk is replanned from there. Esc leaves without moving camp. See [Drive Mode](Drive-Mode).

## Other controls

- **🌙 / ☀** in the panel header switches between light and dark mode. The choice is remembered on this device.
- **?** opens *How it works*: a short guide, the science goal, the NASA data used, and the method in detail.
