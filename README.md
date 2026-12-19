# RN-Cluster-Example

Map clustering in an Expo app with [Supercluster](https://www.npmjs.com/package/supercluster), from the skate map in Own the Spot. On iOS, drawing hundreds of custom marker images slowed the map, so nearby spots are grouped into one marker with a count. A spot on its own keeps its own pin.

**Write-up:** [When a map has too many pins](https://skate.dev/writing/map-clustering/)

## How it works

- [`utils/MapUtils.js`](utils/MapUtils.js) passes the visible bounds and a zoom level derived from the region to Supercluster's `getClusters`.
- [`components/ClusterMarker.js`](components/ClusterMarker.js) draws a cluster as a small bubble with its count.
- [react-native-maps](https://www.npmjs.com/package/react-native-maps) draws the markers.

## Running it

This targets Expo SDK 31 (2018) and is kept as a reference. It won't run on a current Expo release without upgrading.

```sh
yarn
yarn start
```

The follow-up, [RN-Cluster-Example2](https://github.com/chernandez7/RN-Cluster-Example2), replaces the hand-rolled clustering with a library component.
