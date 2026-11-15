# Configuration

Dora reads environment variables, or a `.env` file in its working directory. Every variable is optional: the defaults
make `docker compose up` work on a fresh machine. The template is
[`.env.example`](https://github.com/Constantin-Hentgen/dora/blob/main/.env.example).

## Routing

| Variable | Default | Meaning |
|---|---|---|
| `BROUTER_URL` | `http://localhost:17777/brouter` (compose: `http://brouter:17777/brouter`) | BRouter HTTP endpoint. `[Since v0.1.0]` |
| `BROUTER_TIMEOUT_S` | `15` | Timeout of a single BRouter call, in seconds. `[Since v0.1.0]` |
| `REQUEST_TIMEOUT_S` | `45` | Total time budget of one loop request, in seconds. `[Since v0.1.0]` |

**The public BRouter.** `BROUTER_URL=https://brouter.de/brouter` works without hosting anything, but it is a free
community server that answers **HTTP 403** when hammered. When Dora sees that URL, `/health` probes it at most every
5 minutes `[Since v0.1.0]`, and the loop generator (milestone 2) keeps to a few calls per request, never more than 4 in
parallel. Self-host for anything beyond personal use.

## Service

| Variable | Default | Meaning |
|---|---|---|
| `USER_AGENT` | `dora-routes/{version} (+https://github.com/Constantin-Hentgen/dora)` | Sent to BRouter, Nominatim and tile servers; `{version}` is replaced. Keep it generic: never put a name or e-mail here. `[Since v0.1.0]` |
| `LOG_LEVEL` | `INFO` | Python logging level. `[Since v0.1.0]` |

## BRouter segments (`dora-segments`)

| Variable | Default | Meaning |
|---|---|---|
| `SEGMENTS_BBOX` | `-4.8,41.3,9.6,51.1` | Area to download, as `min_lon,min_lat,max_lon,max_lat`. The default covers mainland France and Corsica (9 tiles, about 1.5 GB). `[Since v0.1.0]` |
| `SEGMENTS_BASE_URL` | `https://brouter.de/brouter/segments4/` | Where the rd5 tiles are downloaded from. `[Since v0.1.0]` |
| `SEGMENTS_DIR` | `./segments4` (Docker image: `/segments4`) | Where the tiles are written. `[Since v0.1.0]` |

## docker compose only

These are read by `docker-compose.yml`, not by Dora itself.

| Variable | Default | Meaning |
|---|---|---|
| `DORA_PORT` | `8000` | Host port of the API. `[Since v0.1.0]` |
| `DORA_IMAGE` | `ghcr.io/constantin-hentgen/dora:latest` | Image for `dora` and `segments`. Built locally from the repo until images are published. `[Since v0.1.0]` |
| `BROUTER_IMAGE` | `ghcr.io/abrensch/brouter:v1.7.8` | BRouter image. `[Since v0.1.0]` |
| `BROUTER_MAXTHREADS` | `4` | BRouter worker threads; Dora sends at most 4 routing calls at once. `[Since v0.1.0]` |
| `BROUTER_JAVA_OPTS` | `-Xmx1024M -Xms128M -Xmn8M -DmaxRunningTime=60 …` | JVM options; 1 GB heap is enough for 150 km bike loops. `[Since v0.1.0]` |
