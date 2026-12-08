# Self-hosting

`[Since v0.1.0]`

## Requirements

- Docker with Compose v2.24 or later.
- About 2 GB of disk for France's map data, and 1.5 GB of RAM for BRouter.

## Start

```sh
git clone https://github.com/Constantin-Hentgen/Dora && cd Dora
cp .env.example .env          # optional: edit SEGMENTS_BBOX if you are not in France
docker compose up -d
curl localhost:8000/health
```

Three services start in order:

1. **`segments`** downloads the BRouter map tiles (rd5 files) for `SEGMENTS_BBOX` into the `segments` volume. The
   first time this is about 1.5 GB for France and takes a few minutes. On later starts it only checks the tiles are
   current (one HEAD request per tile). `[Changed in v0.11.0]` It then stays up (`dora-segments --serve`) and becomes
   *healthy* once every tile is there; before, it exited and showed as a stopped container. If the segment server
   is down, it keeps the tiles it has and tries again later (after 1 minute, then 2, up to 1 hour).
2. **`brouter`** starts once `segments` is healthy. It is not exposed on the host; only Dora talks to it.
3. **`dora`** serves the API on port `DORA_PORT` (default 8000), with the OpenAPI docs at `/docs`.

`GET /health` returns 200 when BRouter answers and 503 otherwise; the Docker healthcheck uses it.

## Places to pass by

`[Since v0.10.0]` `pass_by` (viewpoints, food shops…) reads a small local index. Put the extract of your region in `.env`, from [download.geofabrik.de](https://download.geofabrik.de/):

```sh
PLACES_EXTRACT_URL=https://download.geofabrik.de/europe/france/ile-de-france-latest.osm.pbf
```

then build it, once and then monthly:

```sh
docker compose run --rm places
```

Île-de-France: 325 MB downloaded, about 2 minutes, 670 MB of RAM at peak, a 3 MB index. No restart needed. Outside Docker: `pip install "dora-routes[places] @ git+https://github.com/Constantin-Hentgen/Dora"` then `dora-places`. Without an index Dora asks the public Overpass server, which often fails. The compose service has not been run on a real Docker host yet.

## Keep the map data up to date

OpenStreetMap changes every day and the public segment server rebuilds tiles about weekly. A monthly refresh is plenty
for loop routing.

`[Since v0.11.0]` The `segments` container does it by itself: it refreshes the tiles every `SEGMENTS_EVERY` (default
`30d`; `12h`, `2w`… also work, at least `1h`). No cron line and no restart of `brouter` are needed.

- Only tiles that changed upstream are downloaded (same size and `Last-Modified` → skipped).
- Each tile is written to a `.part` file, then renamed, so BRouter never reads a half-written tile.
- BRouter opens the tiles again for each request, so it reads a replaced tile on the next request. This comes from
  reading BRouter's source and has not been measured on a running stack. If loops fail after a refresh with
  `lookup version mismatch`, see *Updating BRouter* below.
- `docker stop` ends the container at once, with exit code 0.

The three modes of the command, `[Since v0.11.0]`:

| Command | What it does |
|---|---|
| `dora-segments --serve` | Syncs the tiles, then stays up. Add `--every 30d` to refresh in place. |
| `dora-segments --check` | Exits 0 when every tile of the area is in the folder, 1 otherwise. Uses no network: it is the Docker healthcheck. Tiles that do not exist upstream (open sea) are accepted. |
| `dora-segments --ok-if-present` | The one-shot form, as before v0.11.0: sync, then exit. |

Before v0.11.0, or if you keep the one-shot form, refresh with a cron line on the host and restart BRouter:

```cron
0 4 1 * *  cd /path/to/Dora && docker compose run --rm segments && docker compose restart brouter
```

The healthcheck waits up to 1 hour for the first download (`start_period`). On a slow line or a large area, raise it
in `docker-compose.yml`. The full stack with the new mode has not been run on a real Docker host yet: CI tests the
`segments` container alone.

Outside Docker, the same command is `dora-segments` (from `pip install "dora-routes @ git+https://github.com/Constantin-Hentgen/Dora"`, not on PyPI):

```sh
dora-segments --dir ./segments4                        # SEGMENTS_BBOX, default France
dora-segments --bbox 5.8,45.0,7.2,46.5 --dry-run      # list the tiles of another area
dora-segments --force                                  # re-download everything
```

## The Docker image

`[Changed in v0.3.0]` There is no published image: `docker compose up -d` builds `dora:local` from the checkout
(the `dora` and `segments` services share it). After `git pull`, run `docker compose up -d --build`. To use an image
you built or host elsewhere, set `DORA_IMAGE` in `.env`.

## The BRouter image

`[Changed in v0.5.0]` `brouter` is built from `brouter.Dockerfile`: BRouter's image (`BROUTER_IMAGE`, pinned by digest)
plus Dora's profiles in `profiles2/`. `docker compose up -d --build` rebuilds it after a `git pull`. This is also what
lets you add Dora to another stack with a remote build (see [[Bob-integration]]).

## Updating BRouter

`[Changed in v0.2.0]` Segment files are rebuilt upstream with BRouter's current lookup table. A BRouter that is too
old refuses them with `lookup version mismatch (old rd5?)`; that happened with the v1.7.8 image shipped in v0.1.0.
Upstream publishes no release images after v1.7.8, so `docker-compose.yml` pins a `master` build by digest.

If the mismatch error appears after a segment refresh, BRouter needs a newer build:

```sh
docker pull ghcr.io/abrensch/brouter:master
docker inspect --format '{{index .RepoDigests 0}}' ghcr.io/abrensch/brouter:master
```

Put the printed `ghcr.io/abrensch/brouter@sha256:…` in `BROUTER_IMAGE` (in `.env`), then `docker compose up -d brouter`.
New Dora releases update the default.

## Another region

Set `SEGMENTS_BBOX` to `min_lon,min_lat,max_lon,max_lat`. Tiles are 5°×5°, so a whole country is usually 2 to 9 tiles.
Then run `docker compose up -d segments` (`[Changed in v0.11.0]`; before: `docker compose run --rm segments &&
docker compose restart brouter`). Tiles from the old area stay in the volume until you remove them.

## Without hosting BRouter

Set `BROUTER_URL=https://brouter.de/brouter` and run only the `dora` service: `docker compose up -d --no-deps dora`.
Read the throttling notes in [[Configuration]] first. The public instance cannot load Dora's custom profiles, so
running falls back to `hiking-mountain` there (see [[Profiles]]). With your own BRouter outside this compose file, put
`profiles/running-deserted.brf` in its `profiles2` folder.
