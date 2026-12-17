# CAMPUS GO — PSG iTech Smart Campus Navigator

A responsive, browser-based campus navigator using Leaflet/OpenStreetMap, the browser Geolocation API, Web Speech APIs, and mapped pedestrian routes from a public Valhalla service. It includes searchable campus-place listings, E1–E8 block details, verified floor-plan/classroom search tools, favourites and recents, navigation controls, English/Tamil assistant input, language and theme preferences, and profile/about panels.

## Single-file version

[`campus_go.html`](./campus_go.html) bundles the app markup, styles, JavaScript, and campus location data in one HTML file. Leaflet, map tiles, Google Fonts, and walking-route requests still need an internet connection. Upload this file as `index.html` to a static host such as GitHub Pages if you want it to open at the site's root URL.

## Run locally

1. Open this folder in VS Code and start **Live Server** for `index.html`, or serve the folder with a static HTTP server, for example:

   ```powershell
   py -m http.server 8000
   ```

2. Open the localhost URL in a modern browser. Do not use `file://`: the app fetches its JSON data and GPS requires a secure context (HTTPS or localhost). The standalone `campus_go.html` bundle can be opened or hosted by itself.
3. Allow location access and select **Start tracking** or **My location**. The app uses `navigator.geolocation.watchPosition()` and never simulates a live fix.

An internet connection is needed for Leaflet, map tiles, fonts, and pedestrian routing. Browser support and permission are required for microphone recognition and speech synthesis.

## Campus location data and verification

Campus records are maintained in [`campus-locations.json`](./campus-locations.json). The supplied coordinate (11.064754, 77.093565) is shown only as a campus-level reference; it is not a building, gate, entrance, or routable destination.

The requested locations are listed for search and planning, but a place is not routable or shown as a mapped destination until its identity and exact coordinates have been verified. In particular, E8 is included for administrator verification and configuration. The current entries do not contain verified building coordinates. Some descriptions retain source links from existing project notes (including the official visit page), but the official site could not be fetched in this environment, so confirm source claims directly before publishing.

To configure a verified location, an administrator should edit its record in `campus-locations.json` only after confirming the location with an official campus source. Replace the `coordinates: null` value with a `latitude` and `longitude` taken from the verified source, add that source URL, and set `verification` to `officially_verified`. Do not mark a place verified while coordinates are unknown.

```json
"coordinates": null,
"verification": "requires_official_verification"
```

Marking an entry verified causes it to appear as a map marker and enables route requests. Emergency contacts remain empty unless an official number is confirmed.

Official references: [PSG iTech](https://psgitech.ac.in/), [Contact](https://psgitech.ac.in/contact), and [Visit PSG iTech](https://sdc.psgitech.ac.in/IAC/visit.php).

## Features and limitations

- Search all listed places and filter by category; save favourites and recent selections in browser storage.
- Nearby sorting uses live GPS and verified place coordinates; it explains when no verified nearby data is available.
- Start/stop live GPS tracking, display coordinates and reported accuracy, and recenter on the current GPS fix.
- Start/stop and recalculate walking navigation; route distance, estimated time, arrival, and alternate routes appear only when the routing service returns mapped directions.
- Select destinations from search or verified map markers. Indoor routes are not provided. Unverified locations cannot be routed, and no straight-line route is drawn as a substitute.
- Assistant text input works as an alternative to Web Speech recognition. English and Tamil language selection is available; recognition and speech synthesis availability depends on the browser and its installed voices.
- Theme, language, favourites, and recent places are stored locally in the current browser.
- Each E1–E8 card opens its block details. Floor selectors appear only for administrator-configured floor plans; currently no verified floor blueprints or classroom coordinates have been supplied, so the app displays an explicit unavailable message instead of sample plans.
- Classroom search, marker highlighting, zoom/reset, classroom favourites, and recently viewed classrooms work when verified floor data exists.
- The **Admin** panel in Profile accepts a verified HTTPS source, an HTTPS blueprint image URL or an uploaded PNG/JPEG/WebP/GIF image (up to 2 MB), and classroom marker positions as percentages. It validates input and saves only to this browser’s local storage; there is no sign-in, shared database, or independent verification. Use **Export JSON** to back up/share data and **Import JSON** to load it on another browser.
- Imported floor data must use the academic block ids (`e1` through `e8`), a unique floor `id` and `name`, an HTTPS `source`, `verified: true`, a blueprint URL or `data:image/...;base64,...` image, and a `rooms` array. Each room uses a name and numeric `x`/`y` percentage values from 0 to 100. Example room: `{"name":"Room 101","x":34,"y":22,"description":"Optional room details"}`.

GPS coordinates are sent to the public Valhalla routing service only when requesting a route to a verified destination. OpenStreetMap tiles and the routing service can be unavailable or rate-limited; errors are shown rather than replaced with invented paths. This app is not an emergency or indoor navigation system.

## Functional verification checklist

- [x] Opened all eight E1–E8 cards; verified Back and Home close the details view and each block shows the no-blueprint explanation when no data exists.
- [x] Confirmed classroom search gives a useful no-match message with no configured classroom data.
- [x] Used a temporary browser-only floor-plan fixture to verify floor selection, markers, classroom detail/search, zoom/reset, classroom favourites, and recent classrooms; removed the fixture afterward.
- [x] Added and removed a floor in Admin; confirmed malformed imported data produces an explicit error. Confirmed Export creates and clicks a connected JSON download link.
- [x] Checked a 390px mobile viewport for horizontal overflow; exercised light/dark mode, English/Tamil switching, and typed assistant search.
- [ ] Physical GPS permission/position changes and microphone speech recognition require a real browser/device permission and were not simulated. The app does not substitute fake GPS or speech data.
- [ ] No official floor-plan files or verified building coordinates were provided, so real classroom routing and outdoor navigation to these destinations remain unavailable until verified data is entered.
