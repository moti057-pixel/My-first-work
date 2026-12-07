# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, client-only web app (Hebrew, RTL) for locating Israeli land parcels (גוש/חלקה) or coordinates (נ״צ) on aerial imagery. There is no build step, package manager, server, or test suite: each page is one self-contained HTML file with inline CSS and JS, and libraries load from cdnjs. The site is served by GitHub Pages from `main`.

The owner talks in Hebrew. Reply in Hebrew, and keep UI text, code comments and the README in Hebrew.

## Files

- `index.html` – the main full-screen map (the primary URL). Most feature work happens here.
- `sheet.html` – the full page: parcel tables, polygon drawing with area per parcel, and a printable A4 "תשריט" (official-style plan sheet). Separate code from `index.html`; the two don't share JS.
- `map.html` – old URL, redirects to `./`, keeping query string and hash.
- `README.md` – user-facing feature list in Hebrew. Update it whenever a feature changes.

## Architecture (index.html)

One inline `<script>` with global `const`s and function declarations, split into sections marked `// ---------- <name> ----------`. Code in the page and test scripts relies on these globals (`map`, `state`, `gushLayer`, `parcelLayer`, `OVERLAYS`, `setOverlay`, `showParcels`, `identifyPlanning`, `identifyAll`, `pinMode`, `infoMode`, ...).

Data sources:
- **Parcels**: Survey of Israel ArcGIS FeatureServer (`PARCELS_URL`, `services8.arcgis.com/.../חלקות`), queried with `fetch` and `f=geojson` through `queryParcels()`. At most 2000 features per request, so whole blocks load in pages (`loadGush`).
- **Planning and boundaries**: Israel Planning Administration MapServers `XPLAN` (layer 1 = plans, 4 = plots/land use) and `GVUL` (1 = municipalities, 2 = local councils, 3 = planning committees). These servers don't allow CORS, so attribute queries go through `jsonp()`/`queryAt()`. Map drawing uses `DynamicLayer`, which fetches `/export` images, with `dynamicLayers` JSON for custom styling. The XPLAN firewall blocks `= ... AND` in `where` clauses and has a length limit of about 1000 characters. That's why `PLOT_WHERE` is written as `NOT (... OR ...)`.
- **Imagery date**: Esri World Imagery metadata service, also via JSONP.
- Coordinates: Israeli Transverse Mercator (ITM) is defined in proj4 as `'ITM'`. `toITM()` and `parseCoords()` convert, and `parseCoords` auto-detects ITM vs lat/lng and swapped order.

Map-click modes (all in the `map.on('click')` handler near the end, plus `click` handlers on `gushLayer` features and uploaded-file layers, which call `stopPropagation`). Any new mode must be handled in all three places:
1. `pinMode` (📌 control): adds red pins. Tapping a pin toggles green, and contextmenu/long-press deletes it.
2. `infoMode` (ℹ️ control): `identifyAll()` opens one popup with coordinates, parcel (all fields), municipality and committee, plots and plans. It queries every source whatever the layer visibility.
3. Default: `locatePoint()` (parcel lookup into the search result bar) plus `identifyPlanning()` (popup only for overlay layers that are on).
Pin mode and info mode turn each other off.

State and persistence:
- The URL query (`gush`, `helka`, `pt`) is kept in sync with `updateUrl()` and read on load, so links can be shared.
- localStorage keys: `parcel-map-layers` (base map and overlays) and `parcel-map-pins`. `sheet.html` also stores a logo and the user's name and unit.
- Helka input accepts lists and ranges (`49,50,51`, `49-51`). See `parseHelkot`/`formatHelkot`.

Mobile layout matters: the owner uses a phone. Map controls sit below the floating search card (`--card-h`). Bottom strips (`.pins-bar`, `.info-hint`) sit at bottom-left, clear of the nav buttons (`.actions`) at bottom-right. Don't add large panels over the map: an earlier panel blocked taps meant for the map.

## Running and testing

There is nothing to build. Open the HTML file, or serve the folder (`python3 -m http.server`).

In cloud sessions cdnjs and the GIS servers are blocked by the network proxy. Test with Playwright (preinstalled): install Leaflet and proj4 locally (`npm i leaflet@1.9.4 proj4@2.9.2` in the scratchpad), then:
- route `cdnjs.cloudflare.com` requests to the local `node_modules/.../dist` files;
- mock `services8.arcgis.com` with GeoJSON, and mock `ags.iplan.gov.il` by answering with `${callback}(${json})` (read `callback` from the query string);
- drive the page with `page.evaluate` using the globals above (e.g. `map.setView`, `setOverlay`, `gushLayer.addData`);
- for mobile checks use `devices['Pixel 7']` and keep tap coordinates inside the 412×839 viewport.

## Workflow the owner expects

For every change: create a `claude/<topic>` branch, commit, push, open a PR and merge it to `main`. Use a Hebrew PR title and body, and run a Playwright check first.
- `gh pr create` fails (GraphQL is blocked). Use REST: `gh api repos/moti057-pixel/my-first-work/pulls -f title=... -f head=... -f base=main -F body=@file`, then `gh api -X PUT .../pulls/<n>/merge -f merge_method=merge`. A 502 or "Merge already in progress" usually clears after about a minute.
- The clone is shallow, with a fetch refspec for `main` only. After pushing a new branch, add `+refs/heads/<branch>:refs/remotes/origin/<branch>` to `remote.origin.fetch` and fetch it, or the stop hook reports the branch as unpushed.
- Pages deploys about 1 minute after the merge (check with `gh api repos/.../actions/runs`). The Pages CDN caches for about 10 minutes, so if the owner doesn't see a change yet, suggest `?v=<n>` or waiting.
