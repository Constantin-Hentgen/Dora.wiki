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

1. **`segments`** downloads the BRouter map tiles (rd5 files) for `SEGMENTS_BBOX` into the `segments` volume, then
   exits. The first time this is about 1.5 GB for France and takes a few minutes. On later starts it only checks the
   tiles are current (one HEAD request per tile). If the segment server is down but tiles are already there, it lets
   the stack start anyway (`--ok-if-present`).
2. **`brouter`** starts once the tiles are there. It is not exposed on the host; only Dora talks to it.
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
for loop routing. Add a cron line on the host:

```cron
0 4 1 * *  cd /path/to/Dora && docker compose run --rm segments && docker compose restart brouter
```

- Only tiles that changed upstream are downloaded (same size and `Last-Modified` → skipped).
- Each tile is written to a `.part` file, then renamed, so BRouter never reads a half-written tile.
- BRouter keeps tiles open, hence the restart afterwards.
- The command exits non-zero if a tile could not be refreshed, so cron mails you.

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
Then run `docker compose run --rm segments && docker compose restart brouter`. Tiles from the old area stay in the
volume until you remove them.

## Without hosting BRouter

Set `BROUTER_URL=https://brouter.de/brouter` and run only the `dora` service: `docker compose up -d --no-deps dora`.
Read the throttling notes in [[Configuration]] first. The public instance cannot load Dora's custom profiles, so
running falls back to `hiking-mountain` there (see [[Profiles]]). With your own BRouter outside this compose file, put
`profiles/running-deserted.brf` in its `profiles2` folder.
