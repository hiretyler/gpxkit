# GPXkit

A single-file browser tool for reshaping GPS traces. Drop in a GPX file to convert
it to KML, trim dead points off either end of a track or route, and export the
result back out as GPX or KML.

No install, no build, no server, no upload. Open `index.html` in a browser and the
whole app is there. Files never leave your machine - parsing and export both run
locally, and the only network request is the Google Fonts stylesheet.

## Use it

    open index.html

Then drag a `.gpx` file onto the drop zone.

## What it does

- **Convert** GPX tracks, routes, and waypoints to KML.
- **Trim** points from the start and end of a track or route with paired sliders.
  The portion being cut previews as a faint dashed line before you commit to it.
- **Preview** the route as an inline SVG map with zoom, pan, and point markers.
- **Inspect** total distance, duration, point count, and start/end timestamps.
- **Re-export** the trimmed result as GPX, or the whole thing as KML.

## Supported input

Standard GPX 1.1: `<trk>`/`<trkseg>`/`<trkpt>`, `<rte>`/`<rtept>`, and top-level
`<wpt>` elements. Elevation and time are carried through to the exports when the
source file has them.
