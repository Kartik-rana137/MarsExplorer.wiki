# Desktop and Android Apps

The planner also comes as a native app for **Windows**, **macOS** and **Android**. Each app runs the whole planner on the device: the Python backend and the built page, with nothing else to install. Map imagery and photos still come from NASA's servers, so the device must be online. To install one, see [Getting Started](Getting-Started#install-an-app).

## How every app works

The same idea on all three systems:

1. The app starts the planner's **Python backend inside itself**, on a local port (`127.0.0.1:41801`, or any free port if that one is taken). The same port each time keeps the page's saved settings, which the web view files under the page's address.
2. The backend serves the **built frontend** at `/` and the API under `/api`, as when it runs on its own.
3. The app shows that address in a **web view**: a browser engine inside the app's window.

The backend finds its files through three settings the app sets before starting it:

| Setting | Points to |
|---|---|
| `MARS_EVA_DATA_DIR` | The data files packed into the app |
| `MARS_EVA_FRONTEND_DIST` | The built page packed into the app |
| `MARS_EVA_CACHE_DIR` | A writable folder for photo lists fetched while running (the packed data is read-only) |

The code that starts the server in a background thread is shared: `backend/app/local_server.py`. It starts uvicorn without its own logging set-up (a windowed app has no console) and waits until the server answers before the app opens the page.

## Windows and macOS

*Code: `desktop/`.*

| File | Purpose |
|---|---|
| `launcher.py` | The app: starts the backend and opens the window |
| `mars-eva-planner.spec` | The PyInstaller recipe that packs everything into one app |
| `requirements.txt` | What the build needs: the backend's libraries, pywebview, PyInstaller and Pillow |
| `icon.png` | The app icon (PyInstaller converts it to `.ico` or `.icns`) |

**The window** is [pywebview](https://pywebview.flowrl.com/), which uses the system's own browser engine: **Edge WebView2** on Windows, **WebKit** on macOS. The window opens at once with a "Loading the terrain…" page while the backend starts (about 5 seconds on Windows, most of it unpacking), then loads the planner. Downloads are switched on for *Save route file*, and links that open a new window (NASA's pages, full-size photos) open in the normal browser. The window's saved settings are kept between runs.

**Packing.** PyInstaller collects Python, the backend package, the libraries it imports (with their licence files), the data files the app reads (not the pipeline's raw downloads) and the built page:

- **Windows**: one file, `MarsEVAPlanner.exe` (about 63 MB). It unpacks itself to a temporary folder each time it starts. The log goes to `%LOCALAPPDATA%\Mars EVA Planner\log.txt`.
- **macOS**: an app bundle, `Mars EVA Planner.app`, delivered in a disk image with a shortcut to Applications. It allows the window to load `http://127.0.0.1` (App Transport Security's local-networking exception). Built for Apple silicon.

**Self-check.** `launcher.py --check` opens no window: it starts the packed backend, plans the default walk, fetches the page and the drive-mode grid, prints the verdict and exits with 0 only if everything worked. The build runs this on every app it makes.

### Build it yourself

On the system you are building for, from the repository root:

```powershell
cd frontend; npm run build; cd ..
python -m venv desktop\.venv
desktop\.venv\Scripts\python -m pip install -r desktop\requirements.txt
desktop\.venv\Scripts\pyinstaller desktop\mars-eva-planner.spec --noconfirm   # the app is then in dist\
dist\MarsEVAPlanner.exe --check
```

To try the launcher without packing: `desktop\.venv\Scripts\python desktop\launcher.py`.

## Android

*Code: `android/`.*

| File | Purpose |
|---|---|
| `app/src/main/java/org/marsexplorer/evaplanner/MainActivity.java` | The whole app: starts Python and shows the page |
| `app/src/main/python/android_server.py` | Starts the backend inside the app |
| `app/build.gradle.kts` | The build: Android settings, Chaquopy, and copying in the backend, its data and the page |
| `app/requirements.txt` | The Python packages packed into the app |
| `smoke-test.sh` | Installs the app on an emulator and checks it plans a walk |

**Python on Android** comes from [Chaquopy](https://chaquo.com/chaquopy/). Phone versions of compiled libraries must be built specially, and not every version exists, so the Android app uses an older set than the desktop:

| Package | Desktop | Android | Why |
|---|---|---|---|
| Python | 3.12 | 3.10 | The newest Python Chaquopy has scipy for |
| numpy | current | 1.23.3 | The newest that scipy 1.8 accepts |
| scipy | current | 1.8.1 | The newest Android build |
| contourpy | current | 1.0.5 | The newest Android build for Python 3.10 |
| pydantic | 2 | 1.10 | pydantic 2 needs a compiled core (pydantic-core) that has no Android build; pydantic 1 is plain Python |
| FastAPI | current | 0.115 | The last FastAPI line that supports pydantic 1 |

The backend is written to work with both sets, and the build runs the backend's tests on both.

**The build** copies `backend/app`, the data files and `frontend/dist` into the app at build time (`bundlePlanner`), so the repository keeps one copy of each. Chaquopy unpacks the data and the page on first start, which is why the first start takes up to a minute.

**The app** (`MainActivity.java`):

- shows a dark "Loading the terrain…" page while Python and the backend start on a background thread;
- opens `http://127.0.0.1:41801/` in a full-screen web view, kept clear of the status bar, navigation bar, camera cut-out and keyboard;
- opens links to other sites in the phone's browser;
- implements the file picker, so *Load route file* works;
- saves route files to the **Downloads** folder through a small bridge the page calls (`window.marsEvaApp.saveFile`), because a web view cannot save page downloads by itself;
- does not restart when the phone is rotated or switches to dark mode, so the plan is not lost.

Plain HTTP is allowed only to `127.0.0.1` and `localhost` (`network_security_config.xml`); everything else must use HTTPS.

| | |
|---|---|
| Package name | `org.marsexplorer.evaplanner` |
| Android versions | 7.0 (API 24) and newer; built for API 35 |
| Processors | arm64-v8a (phones), x86_64 (emulators) |
| Size | about 94 MB |
| Signing | A development (debug) key: fine for installing by hand, not for the Play Store |

### Build it yourself

You need JDK 17, the Android SDK, Gradle 8.11 and Python 3.10 on the path (Chaquopy uses it to install the app's packages):

```bash
cd frontend && npm run build && cd ..
cd android && gradle assembleDebug
# the app: android/app/build/outputs/apk/debug/app-debug.apk
```

## The build workflow

*Code: `.github/workflows/build-apps.yml`.*

GitHub Actions builds and checks all three apps. It runs when:

- a **version tag** such as `v1.0.0` is pushed: the apps are then published as a **release**;
- anything is pushed to the `app-builds` branch;
- someone presses *Run workflow* on the Actions tab.

| Job | Runs on | Does |
|---|---|---|
| Frontend | Ubuntu | Installs, runs the drive-mode physics tests, builds the page |
| Windows app | Windows | Backend tests; packs the app; runs `MarsEVAPlanner.exe --check` |
| Mac app | macOS (Apple silicon) | Backend tests; packs the app; runs it with `--check`; makes the disk image |
| Android app | Ubuntu | Backend tests on the **Android package versions**; builds the app; boots an **Android 14 emulator**, installs the app, starts it, and checks over the device's port that the backend inside it answers, plans the default walk, and serves the page and the drive-mode grid; keeps a screenshot and the device log |
| Publish release | Ubuntu | For tags only: attaches the three apps to a GitHub release |

Each run's apps are also attached to the run as **artifacts** (downloadable while signed in to GitHub, for 90 days). If the Android build or the emulator check fails, the error is repeated as an **annotation** on the run's page (`.github/annotate.py`), because job logs can only be read by the repository's admins.

### Making a release

```bash
git tag -a v1.1.0 -m "Mars EVA Planner 1.1.0"
git push origin v1.1.0
```

About 15 to 20 minutes later the release appears on the [Releases](https://github.com/Kartik-rana137/MarsExplorer/releases) page with the three apps.

## Limits of the apps

- They are **not signed**, so Windows and macOS warn the first time (see [Getting Started](Getting-Started#install-an-app)).
- *Copy link* gives a link that works only on that device while the app is open; share a **route file** instead.
- The Mac app is for **Apple silicon** only.
- Some Android 15 and newer phones use **16 KB memory pages**, which the app's older numpy and scipy builds may not load on.
- The Android app has been checked on an emulator, where the backend inside it plans a walk; how the map and drive mode look and feel on real phones varies with the phone's graphics.
