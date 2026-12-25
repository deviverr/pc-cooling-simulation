# Airframe — PC Builder & Cooling Studio

A free, browser-based PC planning tool with editable 3D hardware, room-to-case airflow, section maps, fit checks, and an electricity and wiring planner.

**[Open Airframe](https://deviverr.github.io/pc-cooling-simulation/)**

![Airframe 3D workspace with airflow through a mesh tower](docs/screenshot.jpg)

## What you can do

- Build from four starting configurations, seven chassis templates, or custom case dimensions.
- Choose CPU, GPU, cooler, and fan profiles; edit dimensions, heat loads, sockets, storage, and power assumptions.
- Inspect solid, glass, or cutaway case panels. Move and rotate case fans with 3D handles, axis constraints, snapping, undo, and redo.
- Follow air from outside the enclosure through intake openings, CPU heatsinks, and GPU coolers to exhausts.
- Explore relative speed, pressure, and heat-source maps in three section planes; download a map as PNG.
- Compare PSU capacity, design DC load, wall-input estimates, reserve, and monthly electricity scenarios.
- Review a PSU connection diagram and declared fit, socket, and connector checks.
- Save builds on your device, share a build in a URL, import/export JSON, and download a standalone HTML build report.

On a computer without WebGL 2 the 3D view is unavailable; flow maps, power planning, fit checks, and reports still work.

No account, backend, tracking, remote fonts, or runtime package downloads. Build data stays in browser storage unless you export or share it. Shared build URLs contain the entered configuration; anyone with the link can read it. Opening a link keeps your own build until you edit the shared one, and Undo returns to it.

## Run locally

Requires Node.js 22+; any other static file server works too.

```sh
npm start
# open http://127.0.0.1:8742/
npm run check
npm test
```

There are no npm dependencies or build step. Serve `web/` over HTTP; browser modules and workers do not run correctly from a `file://` URL. The Three.js dependency and its MIT license are included in `web/vendor/`.

## Controls

Drag the empty viewport to orbit; use the wheel to zoom. Select a fan to edit it. `G` moves, `R` rotates, `X/Y/Z` constrain an axis, `F` focuses, and Escape deselects the fan. The fan editor also exposes numeric transforms and snapping. Use the on-screen Guide for the full workflow.

## Accuracy and scope

Airframe is an exploratory planning tool. The airflow field is a coarse steady pressure projection with modeled fan forcing, porous heatsinks, and solid obstacles. It is not calibrated against a specific physical PC or validated as engineering CFD. Path counts are sampled visualization routes, not airflow percentages. Heat-source maps show prescribed heat; temperature cards use a separate simplified thermal estimate and stop at “>110 °C”, where real parts would throttle or shut down.

Component geometry is generic and editable, not manufacturer CAD. Named CPU/GPU power figures are reference values, and CPU TDP is distinct from electrical draw. PSU efficiency, load budgets, prices, and operating hours are user assumptions. Fit checks cannot certify BIOS, memory QVL, cable bend radius, every physical interference, or electrical safety. Verify your exact component manuals, dimensions, and PSU cable compatibility before buying or assembling parts.

See [model details](docs/MODEL.md) and [sources](docs/SOURCES.md).

## Deployment

GitHub Pages serves the generated `gh-pages` branch. In Repository Settings → Pages, select **Deploy from a branch**, branch **gh-pages**, folder **/ (root)**. Only the contents of `web/` are published.

After committing a change to `main`, publish a tested static snapshot with:

```sh
sh scripts/publish-pages.sh
```

The script runs syntax and numerical/builder checks, requires tracked changes to be committed, then pushes a subtree snapshot to `gh-pages`. Pull requests and the manual **Verify application** workflow can also run the checks on GitHub-hosted runners when those runners are available to the account.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). MIT licensed; third-party licenses remain with their respective files.
