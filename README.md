# Virgin Islands, British — OpenStreetMap places and cities

The named places and the cities of **Virgin Islands, British** (VG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,798 places in 1 part(s) of this repository
- 36 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **5 towns** and 31 smaller settlements, 36 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| East End | town | 18.4412 | -64.5569 |
| Little Mountain | town | 18.4498 | -64.5510 |
| Parham Town | town | 18.4385 | -64.5710 |
| Road Town | town | 18.4258 | -64.6231 |
| Spanish Town | town | 18.4464 | -64.4346 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
