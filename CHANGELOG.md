# Changelog

## 0.1.0 — 2026-12-05

First release of MacMock for the team: mock the location of iOS Simulators, physical iOS devices and Android emulators from one Mac app.

### New

- Teleport one or many devices from the map: click to drop a pin, search a place, or paste coordinates or a map URL
- Saved Locations with tags, radius, bulk import and export, and assignment to Known Devices
- Route builder: add and drag Waypoints, snap to roads (walking or driving), speed profiles, and import or export route files
- Route playback with play, pause, scrubbing and live progress
- History of every teleport and Simulation, with trails on the map and the outcome of each Simulation
- Devices sidebar that keeps offline devices visible, with tags, identity colors and per-device diagnostics
- Map tools: crosshair and distance measure, live cursor coordinates, map styles, 3D, and clustering of overlapping pins
- Backup export and restore
- Background engine (`macmock serve`) that keeps running when the window closes
- In-app updates: the Update button installs new releases with no Gatekeeper prompt

### Known issues

- Physical iOS devices need Xcode installed. Without it they show a generic name and iOS version (#824).
- Physical Android devices are untested and need a companion app that doesn't exist yet. Android emulators work through adb but haven't been checked end to end in the app yet (#852).
