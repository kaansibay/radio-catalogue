# radio-catalogue

Station catalogue for an internet radio app (proof of concept).

- `stations.json`: the catalogue, schema v1 (`schemaVersion`, `version`, `generatedAt`, `stations`).
- Served by GitHub Pages; the app downloads it, validates it and falls back to its bundled copy.
- Updated by a nightly health check that marks stations that do not play as `"health": {"status": "failing"}`.

Changes are made by the health check script in the app repository; do not edit by hand.

## Logos

`logos/<station-id>.png`: 512 px square PNG copies of station logos, made from public sources
(the station's own website, Radio Browser favicons, Wikimedia Commons) by
`scripts/fetch-logos.py` in the app repository. They are **placeholders for the proof of concept
only**. Using a station's logo in a released app needs that station's permission.

`logoOnDarkURL` (optional): a second file for a logo that does not read on a dark background,
drawn on the Apple TV and on the iPhone in dark mode (for example
`logos/radio-alhara-on-light.png`, the designer's light-tile version). Builds that do not know the
field ignore it.

## Health log

`health-log.jsonl`: one JSON line per change, written by the nightly job: a station hidden
(3 failed nightly runs in a row), back, warning started or cleared, logo broken or fixed. Fields:
`time` (UTC), `id`, `name`, `event`, `reason`, `consecutiveFailures`, `nightly`. Lines marked
`backfilled` were rebuilt from this repo's history on 29 Nov 2026.
