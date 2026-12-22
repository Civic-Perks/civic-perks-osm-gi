# Gibraltar — OpenStreetMap places and cities

The named places and the cities of **Gibraltar** (GI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,583 places in 1 part(s) of this repository
- 19 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 126 transport stops and 38 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **0 towns** and 18 smaller settlements, 19 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Gibraltar | city | 36.1408 | -5.3541 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
