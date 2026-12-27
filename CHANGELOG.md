# Changelog

## 1.0.0 — 2026-12-25

First tagged release. The site has been public since October 2026; this version fixes problems found while preparing the release.

### Fixed

- Without WebGL the whole page stopped working. Now only the 3D view is unavailable.
- With browser storage blocked the page did not start.
- Edits made after opening or copying a build link were lost on reload. Opening a link in an open tab did nothing.
- Changing the build name, PSU, or similar fields disconnected the fan cards, so later fan edits were lost.
- Resetting a duplicated fan onto a mount already in use later deleted it. It now moves to a free mount.
- The recommended PSU shrank when an idle load was selected. The design load now keeps the reference power of the chosen GPU profile.
- The radiator size selector always returned to 240 mm.
- One edit of a number field took an extra undo step that did nothing; keyboard changes of sliders were not undoable on their own.
- Ctrl+R was blocked, Space toggled the animation instead of pressing the focused button, and Delete removed a fan from other views. Shortcuts now work on non-Latin keyboard layouts.
- Any JSON file was accepted as a build and silently replaced the current one.
- Temperature cards could show values such as 200 °C. They now stop at “>110 °C”.
- Fan speed could be set above the maximum of the applied fan profile.
- A tall motherboard in a very short custom case passed the format check.
- The section map blocked page scrolling on phones and its labels were too small to read.
- `npm start` needed Python; it now needs only Node.js.

### Known limits

- Temperatures, airflow, and pressure are uncalibrated estimates. See [docs/MODEL.md](docs/MODEL.md).
- Bottom-mounted fans affect the airflow estimate but not the solved flow field.
