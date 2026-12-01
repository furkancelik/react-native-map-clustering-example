# React Native Map Clustering Example

**English** · [Türkçe](README.tr.md)

An iOS example from March 2017 that groups map markers into clusters with react-native-maps and supercluster.

> **Status:** Archived. Experiment from 2017, kept for reference; no longer maintained.

When many markers sit close together, drawing each one makes the map unreadable. This example
loads 72 hard-coded points around the center of Isparta, Turkey into a supercluster index and
draws only what the index returns for the visible area: a red circle with a count for a group of
points, a regular pin for a single point. Zooming in splits the clusters until single pins appear.

## Screenshot

![Zooming in splits the red cluster circles into smaller clusters and single pins](ss.gif)

Screen recording from the iOS Simulator (24 seconds, about 35 MB, so it may take a while to load).

## How it works
All the code is in `app/index.js`:

1. `convertPoints()` turns every point into a GeoJSON-style point feature (`coordinates: [long, lat]`).
2. `createCluster()` builds the supercluster index once, in the constructor (`radius: 60`, `maxZoom: 16`, `nodeSize: 128`).
3. `getZoomLevel()` estimates the zoom level from the visible region:
   `Math.round(Math.log(360 / longitudeDelta) / Math.LN2)`.
4. `createRegions()` asks the index for the clusters inside the visible bounding box
   (`region ± delta / 2`) at that zoom level.
5. `renderMarkers()` draws a `MapView.Marker` with a red circle and `point_count` for a cluster,
   and a plain `MapView.Marker` with a title (shown in a callout when tapped) for a single point.
6. `onRegionChange` stores the new region in state, so every pan or zoom re-renders the markers
   with fresh clusters.

## Tech stack
- React Native 0.42.3, React 15.4.2
- react-native-maps `^0.13.1` (Apple Maps on iOS)
- supercluster `^2.3.0`

## Running locally
```bash
npm i
react-native link react-native-maps
react-native run-ios
```

`index.android.js` is still the React Native template, so the example only runs on iOS.

> Written for React Native 0.42 in 2017; it will likely need updates to run on current versions.

## References
- [Blog post (in Turkish, February 2017) on client-side marker clustering with JavaScript](http://berkay.beyaz.us/2017/02/06/javascript-ile-client-side-marker-clustering/)

## Related projects
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — React Native 0.46 playground: `ListView` vs `FlatList` with MobX (2017)
- [react-native-email-tag-input](https://github.com/furkancelik/react-native-email-tag-input) — React Native email input with tag chips (2024)
- [live-vessel-tracker](https://github.com/furkancelik/live-vessel-tracker) — a much later map project: live ship tracking on a 3D globe (2026)
