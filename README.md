# karten

Vector map tiles for offline maps, packed by region. This repository holds map data only.

## Files

The files are in the [releases](https://github.com/kupinastudios/karten/releases), one release per part of the world:

- `overview-...`: zoom levels 0 to 8 for all regions
- `germany-...`, `alps-...`, `usa-south-...` and so on: zoom levels 9 to 14, one file per region

Large regions are split by compass direction, for example `bayern-southeast.bin`. Every tile is stored whole and in exactly one file. Tiles on a border belong to one of the two neighbours.

## Format

Tiles are gzipped Mapbox Vector Tiles in the OpenMapTiles schema. Each file ends with an index, so an app can read only the parts it needs with HTTP range requests.

## Source and license

- Tiles: [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://openmaptiles.org)
- Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/)

The tiles are unchanged, only their arrangement in files is different.