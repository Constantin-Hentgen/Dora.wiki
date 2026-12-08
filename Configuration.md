# Configuration

Dora reads environment variables, or a `.env` file in its working directory. Every variable is optional: the defaults
make `docker compose up` work on a fresh machine. The template is
[`.env.example`](https://github.com/Constantin-Hentgen/Dora/blob/main/.env.example).

## Routing

| Variable | Default | Meaning |
|---|---|---|
| `BROUTER_URL` | `http://localhost:17777/brouter` (compose: `http://brouter:17777/brouter`) | BRouter HTTP endpoint. `[Since v0.1.0]` |
| `BROUTER_TIMEOUT_S` | `15` | Timeout of a single BRouter call, in seconds. `[Since v0.1.0]` |
| `REQUEST_TIMEOUT_S` | `45` | Total time budget of one loop request, in seconds. `[Since v0.1.0]` |
| `BROUTER_MAX_PARALLEL` | `4` | BRouter calls in flight at once, 1–4. Keep `BROUTER_MAXTHREADS` at least as high. `[Since v0.2.0]` |

**The public BRouter.** `BROUTER_URL=https://brouter.de/brouter` works without hosting anything, but it is a free
community server that answers **HTTP 403** when hammered. When Dora sees that URL, `/health` probes it at most every
5 minutes `[Since v0.1.0]`. The loop generator sends at most 4 calls at once, starts them at least 0.5 s apart, and
retries a 403 once after a 3 s pause `[Since v0.2.0]`. A request costs 6 to 24 calls. Self-host for anything beyond
personal use.

## Geocoding and maps

| Variable | Default | Meaning |
|---|---|---|
| `NOMINATIM_URL` | `https://nominatim.openstreetmap.org/search` | Geocoder for `place`. Dora sends at most 1 request per second and caches answers, as Nominatim's policy asks. `[Since v0.2.0]` |
| `PLACES_EXTRACT_URL` | none | `.osm.pbf` of your region (download.geofabrik.de), read by `dora-places`. `[Since v0.10.0]` |
| `PLACES_DB` | `~/.cache/dora-routes/places.sqlite` (Docker image: `/places/places.sqlite`) | Local index of places. When the file exists, Overpass is not asked. `[Since v0.10.0]` |
| `OVERPASS_URL` | `https://overpass-api.de/api/interpreter` | Overpass endpoint for `pass_by`. One small query per request (a circle around the start), spaced by a second and cached. The public server can be at capacity (HTTP 502): Dora then returns the normal loops. Self-host Overpass for volume use. `[Since v0.7.0]` |
| `TILE_URL` | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` | Map tile template. The OSM servers are for low volume: use your own or a commercial server otherwise. `[Since v0.2.0]` |
| `TILE_CACHE_DIR` | `~/.cache/dora-routes/tiles` | Disk cache for tiles (kept 7 days). `[Since v0.2.0]` |
| `MAP_SIZE_PX` | `800` | Width and height of the map image, 200–2000. `[Since v0.2.0]` |

## Service

| Variable | Default | Meaning |
|---|---|---|
| `RESULT_TTL_S` | `900` | How long loops stay downloadable at `GET /v1/loops/{id}.gpx` and `.png`, in seconds. `[Since v0.3.0]` |
| `RESULT_CACHE_SIZE` | `200` | Most loops kept in memory for those downloads (oldest evicted first). `[Since v0.3.0]` |
| `USER_AGENT` | `dora-routes/{version} (+https://github.com/Constantin-Hentgen/Dora)` | Sent to BRouter, Nominatim and tile servers; `{version}` is replaced. Keep it generic: never put a name or e-mail here. `[Since v0.1.0]` |
| `LOG_LEVEL` | `INFO` | Python logging level. `[Since v0.1.0]` |

## BRouter segments (`dora-segments`)

| Variable | Default | Meaning |
|---|---|---|
| `SEGMENTS_BBOX` | `-4.8,41.3,9.6,51.1` | Area to download, as `min_lon,min_lat,max_lon,max_lat`. The default covers mainland France and Corsica (9 tiles, about 1.5 GB). `[Since v0.1.0]` |
| `SEGMENTS_BASE_URL` | `https://brouter.de/brouter/segments4/` | Where the rd5 tiles are downloaded from. `[Since v0.1.0]` |
| `SEGMENTS_DIR` | `./segments4` (Docker image: `/segments4`) | Where the tiles are written. `[Since v0.1.0]` |

`dora-segments --check` reads `SEGMENTS_BBOX` and `SEGMENTS_DIR` too: give the area by the variable, not by `--bbox`
on the command, so that the healthcheck looks at the same tiles. `[Since v0.11.0]`

## docker compose only

These are read by `docker-compose.yml`, not by Dora itself.

| Variable | Default | Meaning |
|---|---|---|
| `DORA_PORT` | `8000` | Host port of the API. `[Since v0.1.0]` |
| `SEGMENTS_EVERY` | `30d` | How often the `segments` container refreshes the tiles (`12h`, `30d`, `2w`…, at least `1h`). `[Since v0.11.0]` |
| `DORA_IMAGE` | `dora:local` | Image for `dora` and `segments`, built from the checkout. Override to use an image you host yourself. `[Changed in v0.3.0]`: was a GHCR name that was never published. |
| `BROUTER_IMAGE` | `ghcr.io/abrensch/brouter@sha256:fbc2a0e4…` | Base BRouter image, pinned by digest; `brouter.Dockerfile` adds Dora's profiles on top (`[Changed in v0.5.0]`). `[Changed in v0.2.0]`: v1.7.8 could not read current segment files; see [[Self-hosting]]. |
| `BROUTER_MAXTHREADS` | `4` | BRouter worker threads; Dora sends at most 4 routing calls at once. `[Since v0.1.0]` |
| `BROUTER_JAVA_OPTS` | `-Xmx1024M -Xms128M -Xmn8M -DmaxRunningTime=60 …` | JVM options; 1 GB heap is enough for long loops. `[Since v0.1.0]` |
