# Self-hosting

`[Since v0.1.0]`

## Requirements

- Docker with Compose v2.24 or later.
- About 2 GB of disk for France's map data, and 1.5 GB of RAM for BRouter.

## Start

```sh
git clone https://github.com/Constantin-Hentgen/dora && cd dora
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

## Keep the map data up to date

OpenStreetMap changes every day and the public segment server rebuilds tiles about weekly. A monthly refresh is plenty
for loop routing. Add a cron line on the host:

```cron
0 4 1 * *  cd /path/to/dora && docker compose run --rm segments && docker compose restart brouter
```

- Only tiles that changed upstream are downloaded (same size and `Last-Modified` → skipped).
- Each tile is written to a `.part` file, then renamed, so BRouter never reads a half-written tile.
- BRouter keeps tiles open, hence the restart afterwards.
- The command exits non-zero if a tile could not be refreshed, so cron mails you.

Outside Docker, the same command is `dora-segments` (from `pip install dora-routes`):

```sh
dora-segments --dir ./segments4                        # SEGMENTS_BBOX, default France
dora-segments --bbox 5.8,45.0,7.2,46.5 --dry-run      # list the tiles of another area
dora-segments --force                                  # re-download everything
```

## Another region

Set `SEGMENTS_BBOX` to `min_lon,min_lat,max_lon,max_lat`. Tiles are 5°×5°, so a whole country is usually 2 to 9 tiles.
Then run `docker compose run --rm segments && docker compose restart brouter`. Tiles from the old area stay in the
volume until you remove them.

## Without hosting BRouter

Set `BROUTER_URL=https://brouter.de/brouter` and run only the `dora` service: `docker compose up -d --no-deps dora`.
Read the throttling notes in [[Configuration]] first.
