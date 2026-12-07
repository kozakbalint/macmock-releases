# Changelog

## 0.3.1 — 2026-12-07

### Fixed

- Show a hover card only when its row's window is key

## 0.3.0 — 2026-12-06

### Improved

- Make a group row's Teleport an icon button
- List only ready devices in Teleport targets
- Give callouts an editable Teleport targets list

### Fixed

- Keep a callout list's scroll when a row's Teleport targets open
- Keep a disabled callout button's reason up while the pointer is on it
- Grow callouts upward and keep scrolled rows clear

## 0.2.0 — 2026-12-05

### Improved

- The Routes tab now comes before History in the sidebar. Routes is ⌘3 and History is ⌘4.

### Fixed

- Teleporting a device to a dropped pin no longer shows both pins at the same spot for a moment.

## 0.1.0 — 2026-12-05

### New

- Teleport one or many devices from the map: drop a pin, search a place, or paste coordinates or a map URL
- Saved Locations with tags, radius and assigned devices
- Route builder: add and drag Waypoints, snap to roads (walking or driving), speed profiles, Route import and GPX export
- Route playback with play, pause, scrubbing and live progress
- History of every teleport and Simulation, with trails on the map
- Devices sidebar that keeps offline devices visible, with tags and identity colors
- Map tools: distance measure, map styles, 3D, and grouping of overlapping pins
- In-app updates from the toolbar's Update button

### Known issues

- Physical iOS devices need Xcode installed. Without it they show a generic name and iOS version (#824).
- Physical Android devices are untested. Android emulators haven't been checked end to end yet (#852).
