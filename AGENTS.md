# AGENTS.md

## Cursor Cloud specific instructions

OnTheSpot is a single **PyQt5 desktop application** (a Spotify media downloader) — there is no
web backend, database, or service to host. Setup/run/build details live in `README.md`
(section 1) and the pinned deps in `requirements.txt`.

### Environment
- Python deps live in a local venv at `./venv` (gitignored), refreshed by the startup update
  script (`python3 -m venv venv` + `venv/bin/pip install -r requirements.txt`). Activate with
  `source venv/bin/activate`.
- System packages are already installed in the VM snapshot and are NOT in the update script:
  `python3.12-venv`, `ffmpeg`, jpeg/zlib/etc. dev headers (`libjpeg-dev zlib1g-dev
  libtiff5-dev libfreetype-dev liblcms2-dev libwebp-dev libopenjp2-7-dev`) needed because the
  pinned `Pillow==9.5.0` compiles from source on Python 3.12, and Qt/X11 runtime libs
  (`libxcb*`, `libxkbcommon-x11-0`, `libgl1`, `libegl1`, `libfontconfig1`, etc.). If Pillow
  fails to build or Qt fails to load `xcb`, those system packages are the cause.

### Running the app (GUI — needs a display)
- A live X display is available at `DISPLAY=:1` (used by the computer-use desktop). Run:
  `cd src && DISPLAY=:1 python -m onthespot` (or `xvfb-run python -m onthespot` for a purely
  headless run). Must be launched from `src/` (or after installing the wheel, via
  `onthespot_gui`).
- ffmpeg is auto-detected from `$PATH`; no config needed.
- Config is a JSON file at `~/.config/casualOnTheSpot/config.json`, auto-created on first
  launch. Logs/sessions live under `~/.cache/casualOnTheSpot/`.

### Lint / test / build
- There is **no test suite and no lint config** in this repo. Sanity-check with
  `python -m py_compile` on the sources.
- Build the wheel with `python -m build` (needs `pip install build`); output lands in `dist/`.

### Testing caveat
- End-to-end downloading requires a real Spotify account (added via the Configuration tab) and
  outbound network to Spotify — these are external and cannot be provisioned locally. Without an
  account, search/download show a "login to at least one account" notice; navigating tabs and
  saving settings (persisted to `config.json`) still work and are the safest smoke test.
