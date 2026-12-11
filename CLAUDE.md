# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GPXkit is a single self-contained HTML app: inline CSS, inline vanilla JS, no build
step, no package manager, no framework, no server. There is nothing to install,
build, lint, or test - open the file directly in a browser to run it
(`open index.html` on macOS).

It parses GPX 1.1 and KML files; trims points off either end of a track or route
(with fine-step `-/+` buttons); simplifies tracks via Ramer-Douglas-Peucker;
renders an inline SVG map preview (zoom, pan, dashed cut preview) and a synced
elevation profile; displays metric or imperial stats; exports lossless GPX (by
pruning a clone of the original XML DOM) or KML; and links into MtnMkr.

## Conventions

- **Everything stays in one file.** `index.html` must remain self-contained, with
  inline `<style>` and `<script>`. Do not split out CSS/JS or introduce a build step.
- **No JS dependencies.** No `<script src>`, no CDN libraries, no npm. Google Fonts
  is the only external resource, and the app degrades cleanly without it.
- **Local only.** Files are read through the drop zone and written back via blob
  downloads. No network storage, no analytics. The only `localStorage` write is
  the ephemeral `gpxkit:handoff` key on same-origin "Open in MtnMkr" clicks,
  which MtnMkr deletes immediately on read.
- **The visual identity is deliberate.** Topo-map palette in `:root`: paper/ink
  neutrals, `--blaze` orange for the active route, `--contour` greens for terrain
  accents. Fraunces for display type, Geist for UI, Geist Mono for numbers and
  stats. Extend that system rather than introducing new colors or fonts.

## Code layout

`index.html` is one `<style>` block (header, drop zone, result, elevation profile,
trimmer) followed by one `<script>` split into labelled sections:

- **helpers** - XML traversal (`findAll`, `childText`), `strictNum`/`validCoord`, `haversine`, `indexLine` (precomputed cumulative distance & elevation arrays)
- **parse GPX / KML -> model** - `parseFileText`, `parseGpx` (retains source XML DOM + `rawIdx`), `parseKml`
- **trimming + RDP simplification** - `rdpIndices`, `keptSlice`, `isTrimmed`, `isSimplified`
- **build KML / build GPX** - `buildKml` (omits elevation when missing), `buildGpxFromDom` (lossless GPX DOM pruning), `buildGpxFresh` (strict GPX 1.1 order fallback for KML input)
- **stats & formatting** - O(1) prefix-sum stats, metric/imperial formatters
- **SVG preview** - `initPreview` (persistent SVG layers) and `updatePreview` (fast path/dot updates with preview decimation)
- **elevation profile** - `drawElevation` synced to trim handles
- **zoom / pan** - `applyView`, `zoomBy`
- **flow / trim + simplify UI / downloads + MtnMkr handoff / events**

## History

Extracted from a shared `tools` repo of standalone HTML utilities, with history
rewritten to keep only this file. Commits before the extraction refer to it by its
original name, `gpx-to-kml.html`.
