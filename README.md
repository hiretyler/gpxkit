# GPXkit

A single-file browser tool for inspecting, trimming, simplifying, and converting
GPS traces. Drop in a GPX or KML file to trim dead points off either end, reduce
point density, inspect the elevation profile, convert between GPX and KML, or
open the cleaned track directly in [MtnMkr](https://tgeddes.dev/mtnmkr/).

No install, no build, no server, no upload. Open `index.html` in a browser and the
whole app is there. Files never leave your machine - parsing and export both run
locally, and the only network request is the Google Fonts stylesheet.

## Use it

    open index.html

Then drag a `.gpx` or `.kml` file onto the drop zone.

## What it does

- **Convert** between GPX 1.1 and KML (tracks, routes, `gx:Track`, and waypoints).
- **Trim** points from the start and end of a track or route with paired sliders
  and fine-step `-/+` buttons (hold Shift to step by 10). The portion being cut
  previews as a faint dashed line on both the map and elevation profile.
- **Simplify** noisy recordings with Ramer-Douglas-Peucker tolerance steps (1 m to
  50 m) and live point-reduction feedback.
- **Lossless GPX round-trip**: trimming or simplifying a GPX file prunes only
  removed points from a clone of the original XML, preserving `<trkseg>` breaks,
  metadata, waypoint symbols, and `<extensions>` (HR, cadence, temperature).
- **Inspect** distance, elevation gain/loss, duration, point count, start/end
  timestamps, and a synced elevation profile in metric (`km / m`) or imperial
  (`mi / ft`).
- **Open in MtnMkr**: launches MtnMkr framed on the track's bounding box; when
  hosted on the same origin (`/gpxkit/` and `/mtnmkr/`), transfers the cleaned
  GPX automatically.

## Supported input

- **GPX 1.1**: `<trk>`/`<trkseg>`/`<trkpt>`, `<rte>`/`<rtept>`, and top-level
  `<wpt>` elements.
- **KML**: `<LineString>`, `<LinearRing>`, Google Earth `<gx:Track>`, and
  `<Point>` placemarks.

Malformed or out-of-range coordinates are skipped and reported in a non-blocking
notice.
