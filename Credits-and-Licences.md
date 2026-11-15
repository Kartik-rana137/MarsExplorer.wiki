# Credits and Licences

## Data and imagery

Each dataset, what it is used for and where it comes from is listed in [Data and Pipeline](Data-and-Pipeline#datasets). Some of it belongs to NASA's partners rather than to NASA, and is used under the owner's terms:

| Material | Owner | Terms |
|---|---|---|
| Navcam photos, place names, rover path and other NASA/JPL-Caltech material | NASA/JPL | [JPL image use policy](https://www.jpl.nasa.gov/jpl-image-use-policy): free for any use with credit, without implying NASA endorsement |
| HiRISE colour imagery | University of Arizona | [Public domain](https://uahirise.org/media/usage.php); credit requested |
| CTX regional imagery, Mastcam photos | Malin Space Science Systems (MSSS) | [Free for educational and personal use](https://www.msss.com/policies/index.html), with credit |
| 1 m elevation model | USGS Astrogeology | Public domain (US government work) |
| REMS weather, RAD radiation | CAB (Spain), SwRI | Mission data published by NASA |

The map shows each imagery layer's credit line in its corner, and the photo view credits its images.

The Mars gravity and air density come from [NASA's Mars fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/marsfact.html). The Space Exploration Vehicle's mass (about 3,000 kg) comes from [Wikipedia](https://en.wikipedia.org/wiki/Space_Exploration_Vehicle); only that figure is used. Site names and descriptions come from NASA's Curiosity mission blog and news releases. The radiation quality factor is from Hassler et al. 2014, *Science* 343.

## Software

All of these are open source. They are installed by npm or pip, not copied into the repository.

| Part | Library | Licence |
|---|---|---|
| Map | [MapLibre GL JS](https://maplibre.org/) | BSD-3-Clause |
| 3D rover | [three.js](https://threejs.org/) | MIT |
| Frontend build | [Vite](https://vite.dev/), [TypeScript](https://www.typescriptlang.org/) | MIT, Apache 2.0 |
| API | [FastAPI](https://fastapi.tiangolo.com/), [uvicorn](https://www.uvicorn.org/) | MIT, BSD-3-Clause |
| Calculations | [NumPy](https://numpy.org/), [SciPy](https://scipy.org/), [contourpy](https://contourpy.readthedocs.io/) | BSD-3-Clause |
| Data pipeline | [imagecodecs](https://github.com/cgohlke/imagecodecs) | BSD-3-Clause |
| Desktop window | [pywebview](https://pywebview.flowrl.com/) | BSD-3-Clause |
| Windows and Mac packing | [PyInstaller](https://pyinstaller.org/) | GPL 2, with an exception that allows packing any program |
| Python on Android | [Chaquopy](https://chaquo.com/chaquopy/) | MIT |

The apps include the libraries they use, with their licence files.

## Icons

The interface icons are Google's [Material Design icons](https://github.com/google/material-design-icons), used under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Their outlines are copied into `frontend/src/dom.ts`.

## Made for this project

The 3D rover model is built in code, the engine sound is generated as you drive, and the favicon, app icon, dashboard and screenshots are the team's own. No font files are shipped: the app uses fonts already on the viewer's device.

## Team

- Kartik Rana — lead developer
- Aditya Kumar — visualisation
- Aakash Rath — frontend
- Daksh Mishra — visualisation
- Diganth Harish Kavitha — presentation and visualisation
- Poojashree B H
