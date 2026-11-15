# Mars Explorer: Mars EVA Planner

**Mars EVA Planner** is a planning screen for astronauts about to walk out from their rover on Mars. It was built for the NASA Space Apps Hackathon. The crew picks a base camp and the places they want to study, and the planner answers one question: **can we get there, do the work, and get back safely?**

![The planner: a tilted 3D view of Mount Sharp with the walk draped over the terrain, and a floating panel showing the verdict, the walk's total time and the list of stops](https://raw.githubusercontent.com/Kartik-rana137/MarsExplorer/main/docs/screenshot.png)

Everything is computed from real data collected at one place on Mars: the boxwork formations on Mount Sharp, in Gale Crater, where NASA's Curiosity rover has worked since 2025. The data covers 1 m elevation, 25 cm colour imagery, Curiosity's path and photos, and its daily weather and radiation readings.

## What it does

- **Plans a walking route** that avoids ground too steep to walk on and is as quick as the slopes allow.
- **Checks the walk against the suit's air supply and against daylight**, using the sunrise and sunset Curiosity measured on the chosen Martian day.
- **Draws the turn-back line**: the farthest the crew can go, do the planned work, and still walk back in time.
- **Tests a solar storm**: from any point on the route, can the crew reach shelter before the radiation arrives? The storm is the real one Curiosity recorded on 20 May 2024.
- **Gives a plain verdict**: *Safe to go*, *Tight* or *Not safe*, with the reason in one sentence.
- **Shows what the ground looks like** through the photos Curiosity took nearby.
- **Lets you drive the crew's rover** in 3D under real Mars gravity and park it where base camp should be.

## Get it

| | |
|---|---|
| **Apps** (Windows, macOS, Android) | Download from [Releases](https://github.com/Kartik-rana137/MarsExplorer/releases). See [Getting Started](Getting-Started#install-an-app). |
| **From source** | Python backend and TypeScript frontend. See [Getting Started](Getting-Started#run-from-source). |

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installing the apps, running from source, configuration |
| [User Guide](User-Guide) | Every part of the screen and what it does |
| [How the Planner Works](How-the-Planner-Works) | The walking model, route search, time limits, turn-back line, storm test and verdict |
| [Drive Mode](Drive-Mode) | The 3D rover: controls, the rover's mass, and the Mars driving physics |
| [Data and Pipeline](Data-and-Pipeline) | The NASA datasets, how they are turned into the files the backend reads, and how the grid was checked against the rover |
| [Architecture](Architecture) | How the backend and frontend fit together, module by module, and how the 3D map is built |
| [API Reference](API-Reference) | Every HTTP endpoint, with its request and response fields |
| [Desktop and Android Apps](Desktop-and-Android-Apps) | How the apps are packed, and the build workflow that makes and checks them |
| [Development Guide](Development-Guide) | Repository layout, conventions, tests, and how to extend the project |
| [Limits and Assumptions](Limits-and-Assumptions) | What the planner does not know, and the numbers it assumes |
| [Credits and Licences](Credits-and-Licences) | Who owns the data and software, and on what terms |

## How it answers the challenge

| The brief asks for | In this tool |
|---|---|
| A science goal and a matching location | Sampling boxwork ridges and hollows on Mount Sharp. The preset stops are Curiosity's own drill sites. |
| At least three kinds of data, layered | Optical (colour imagery, rover photos), topographic (1 m elevation, slope), atmospheric (daily weather), radiation (surface dose rate, solar storm) |
| Astronaut safety, radiation and space weather | Turn-back line, walk-back rings, storm line, storm drill, radiation dose for the planned walk |
| Suited mobility and a route that avoids obstacles | Walking speed set by the crew and slowed by slope; ground steeper than the crew's limit is off limits |
| A habitat display, tablet or HUD | A habitat planning screen, also as desktop and Android apps |
| Rover point-of-view images | Curiosity's Navcam and Mastcam views at its stops, labelled by compass direction |
| Rovers and working in pairs | Base camp is a pressurised rover for a crew of three, which can be driven over the real terrain |

## Team

Kartik Rana (lead developer), Aditya Kumar (visualisation), Aakash Rath (frontend), Daksh Mishra (visualisation), Diganth Harish Kavitha (presentation and visualisation), Poojashree B H.
