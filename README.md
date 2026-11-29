# radio-catalogue

Station catalogue for an internet radio app (proof of concept).

- `stations.json`: the catalogue, schema v1 (`schemaVersion`, `version`, `generatedAt`, `stations`).
- Served by GitHub Pages; the app downloads it, validates it and falls back to its bundled copy.
- Updated by a nightly health check that marks stations that do not play as `"health": {"status": "failing"}`.

Changes are made by the health check script in the app repository; do not edit by hand.
