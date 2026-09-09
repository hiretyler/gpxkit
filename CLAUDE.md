# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GPXkit is a single self-contained HTML app: inline CSS, inline vanilla JS, no build
step, no package manager, no framework, no server. There is nothing to install,
build, lint, or test - open the file directly in a browser to run it
(`open index.html` on macOS).

It converts GPX tracks, routes, and waypoints to KML; trims points off either end
of a track or route; and re-exports the trimmed result as GPX. An inline SVG
preview renders the route with zoom, pan, and point markers, drawing the portion
being cut as a faint dashed line. Distance and duration stats sit above the map.

## Conventions

- **Everything stays in one file.** `index.html` must remain self-contained, with
  inline `<style>` and `<script>`. Do not split out CSS/JS or introduce a build step.
- **No JS dependencies.** No `<script src>`, no CDN libraries, no npm. Google Fonts
  is the only external resource, and the app degrades cleanly without it.
- **Local only.** Files are read through the drop zone and written back via blob
  downloads. No localStorage, no network storage, no analytics.
- **The visual identity is deliberate.** Topo-map palette in `:root`: paper/ink
  neutrals, `--blaze` orange for the active route, `--contour` greens for terrain
  accents. Fraunces for display type, Geist for UI, Geist Mono for numbers and
  stats. Extend that system rather than introducing new colors or fonts.

## Code layout

`index.html` is one `<style>` block (header, drop zone, result) followed by one
`<script>` split into labelled sections:

- **helpers** - XML traversal (`findAll`, `childText`), `haversine`, `escapeXml`
- **parse GPX -> model** - `parseGpx` returns `{ waypoints, tracks, routes }`
- **build KML / build GPX** - `buildKml` and `buildGpx` serialize the model out
- **trimming** - `trimmedModel` and `isTrimmed` apply the start/end offsets
- **stats + preview** - distance/duration formatting, and `drawPreview` for the SVG map
- **zoom / pan** - `applyView`, `zoomBy`
- **flow / trim UI / downloads / events** - file handling, sliders, blob saves, listeners

The parsed model is the single source of truth. The preview, the stats, and both
exporters all derive from it, so a change in parsing propagates everywhere - which
also means a parsing change needs checking against all three.

## History

Extracted from a shared `tools` repo of standalone HTML utilities, with history
rewritten to keep only this file. Commits before the extraction refer to it by its
original name, `gpx-to-kml.html`.
