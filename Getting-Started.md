# Getting Started

There are two ways to use the planner:

- **Install an app** for Windows, macOS or Android. Everything runs on the device; nothing else needs installing.
- **Run from source**: start the Python backend and the TypeScript frontend yourself. Use this to develop the project.

Either way, the device must be **online**: map imagery and rover photos load from NASA's servers. The planning itself runs on the device.

## Install an app

Download the file for your system from [Releases](https://github.com/Kartik-rana137/MarsExplorer/releases). Each release has three files:

| System | File | How to install |
|---|---|---|
| Windows 10 or 11 | `MarsEVAPlanner.exe` (about 63 MB) | Run it; there is nothing to install. The app is not signed, so Windows may warn about an unknown publisher: choose *More info*, then *Run anyway*. It needs the Microsoft Edge WebView2 Runtime, which Windows normally includes. |
| macOS on Apple silicon (M1 or later) | `Mars-EVA-Planner-mac.dmg` (about 45 MB) | Open the disk image and drag the app to Applications. The app is not signed by Apple, so the first time, try to open it, then go to *System Settings > Privacy & Security* and choose *Open Anyway*. |
| Android 7.0 or newer | `Mars-EVA-Planner-android.apk` (about 94 MB) | Copy the file to the phone and open it, allowing installs from that source when asked. The first start takes up to a minute while the app unpacks. |

The apps keep their settings, window state and downloaded photo lists in:

- Windows: `%LOCALAPPDATA%\Mars EVA Planner` (with a `log.txt` for troubleshooting)
- macOS: `~/Library/Application Support/Mars EVA Planner`
- Android: the app's private storage

How the apps are made is explained in [Desktop and Android Apps](Desktop-and-Android-Apps).

## Run from source

You need **Python 3.12** and **Node.js 20.19 or newer** (23.6 or newer to run the frontend tests). The prepared data is in the repository, so nothing has to be downloaded first.

```powershell
# 1. Backend (from the repository root)
python -m venv backend\.venv
backend\.venv\Scripts\python -m pip install -r backend\requirements.txt
backend\.venv\Scripts\python -m uvicorn app.main:app --app-dir backend --host 0.0.0.0 --port 8001

# 2. Frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**. On macOS or Linux, use `backend/.venv/bin/python` instead of `backend\.venv\Scripts\python`.

The Vite development server forwards every `/api` and `/overlays` request to the backend on port 8001, so the browser only talks to port 5173. The backend's interactive API documentation (Swagger) is at **http://localhost:8001/docs**.

### One port instead of two

Build the frontend, then open the backend's own address:

```powershell
cd frontend; npm run build
# then open http://localhost:8001
```

When `frontend/dist` exists, the backend serves the built page at `/` alongside the API. This is also how the apps work.

### Starting the backend takes a second or two

At start-up the backend loads the terrain grid (`backend/data/terrain.npz`), fits the ground surface used for the 3D tiles, and packs the elevation grid for drive mode. The first plan from a new base camp then runs two searches over the whole area (one out, one back), about 0.15 seconds each; later plans from the same camp reuse them.

## Configuration

Nothing needs configuring for normal use. These settings exist for special set-ups:

| Setting | Where | Default | What it does |
|---|---|---|---|
| `VITE_API_BASE` | environment, or `frontend/.env` | empty (same address as the page) | Where the frontend sends API calls, for a backend on another machine. Also changes where the dev server forwards `/api`. |
| `MARS_EVA_DATA_DIR` | environment of the backend | `backend/data` | Folder holding `terrain.npz`, `weather.json` and the other data files |
| `MARS_EVA_FRONTEND_DIST` | environment of the backend | `frontend/dist` | Built frontend to serve at `/` |
| `MARS_EVA_CACHE_DIR` | environment of the backend | not set (photo lists are saved in the data folder) | A writable folder for photo lists fetched at run time, for when the data folder is read-only |

The last three are used by the apps, which pack the data somewhere read-only.

## Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| "Cannot reach the planning backend." | The backend is not running, or is on another port | Start the backend on port 8001, or set `VITE_API_BASE` |
| "The drive mode could not start: … `elevation_grid` is undefined" | The page is newer than the backend: a backend started before the code was updated is still running | Stop every backend (`netstat -ano \| findstr :8001` must print nothing), pull, start it again |
| Map imagery stays black | No internet connection, or NASA's tile server is slow | Check the connection; tiles at the very edge of NASA's coverage are missing by design |
| "NASA image service unavailable" in the photo view | NASA's raw-image service is slow or down | Try again later; photo lists already fetched are kept |
| The 3D map does not appear | The browser or graphics driver has no WebGL | Use a current Chrome, Edge, Firefox or Safari, with graphics acceleration on |
