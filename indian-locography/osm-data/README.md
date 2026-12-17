# INDIAN LOCOGRAPHY - OpenStreetMap-derived data

The game INDIAN LOCOGRAPHY uses data derived from [OpenStreetMap](https://www.openstreetmap.org/copyright). As the
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) asks, the derived data the game ships is published here.

**Map data (c) OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0.**
These files are also licensed under the ODbL 1.0. Exported on 2026-12-17.

| File | Records |
|---|---|
| `station_buildings.geojson` | 46708 |
| `station_roads.geojson` | 29040 |
| `bridge_roads.geojson` | 71 |
| `river_water.geojson` | 330 |
| `hill_paths.geojson` | 19 |
| `ghat_features.json` | 250 |
| `station_heights.json` | 270 |

## What each file holds
- `station_buildings.geojson`: buildings round each station (from OSM via the OpenMapTiles base map), each as its centre point
  with the footprint's enclosing rectangle (width, length, yaw) and height; railway buildings are those inside OSM's
  `landuse=railway`; transformers, substations, water towers and storage tanks from OSM's tags.
- `station_roads.geojson`: OSM's roads round each station, clipped to a circle and simplified (about 4 m).
- `bridge_roads.geojson`: the roads coming off the road-cum-rail bridges' decks.
- `river_water.geojson`: each river's water (`natural=water`, `waterway=riverbank`) and islands round its rail crossing, simplified (about 15 m).
- `hill_paths.geojson`: the hill and toy lines' tracks (OSM `railway=rail` / `narrow_gauge` from the Geofabrik India extract).
- `ghat_features.json`: rail tunnels and bridges on the ghat lines, given by the game's line (station codes) and the fraction along it.
- `station_heights.json`: the station rail heights - SRTM medians over the platform, checked with OSM's `ele` tags.

Station codes are Indian Railways' station codes. Coordinates are WGS 84 longitude, latitude.

## Other sources the game uses
These are separate sources, used alongside the OpenStreetMap data. They are not part of the files above, and this page does not
license them; each stays under its own terms.
- Track alignments and station data: [India Rail Info](https://indiarailinfo.com/), used with its permission (not open data).
- Elevation: [Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) (SRTM / NASA, GMTED2010 / USGS, ETOPO1 / NOAA) and [OpenTopoData](https://www.opentopodata.org/) (SRTM) - public domain data.
- Base map: the [OpenMapTiles](https://openmaptiles.org/) schema (CC BY 4.0); its map data is OpenStreetMap's, under the ODbL as above.

INDIAN LOCOGRAPHY is an independent game. It is not affiliated with, endorsed by or sponsored by Indian Railways, the Ministry
of Railways, IRCTC or CRIS.
