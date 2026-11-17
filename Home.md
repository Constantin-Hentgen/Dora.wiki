# Dora

**Dora explores the map so you can just run.** Dora is a self-hosted generator of **loop routes** (start = finish)
of a chosen distance, for **running, hiking and walking** (on foot only). It routes with [BRouter](https://github.com/abrensch/brouter)
on OpenStreetMap data and returns each loop as a GPX file, a map image and stats.

> Status: early development. `[Since v0.1.0]`: Docker stack, BRouter segment downloader and `/health`.
> `[Since v0.2.0]`: the loop generator as a Python library, for running. `[Since v0.3.0]`: the HTTP API, a typed
> Python client. `[Since v0.4.0]`: the running profile `running-deserted`.
> Progress is on the
> [project board](https://github.com/users/Constantin-Hentgen/projects/14).

## How it fits together

```
client (e.g. Bob, the Telegram coach) ──HTTP──▶ dora (FastAPI) ──HTTP──▶ BRouter ──reads──▶ rd5 segment files
                                                   │                       ▲                     ▲
                                                   │                profiles/*.brf     dora-segments (monthly)
                                                   └──▶ Nominatim (geocoding), OSM tiles (map images)
```

- **dora** builds loops: start → two waypoints forming a triangle → start, at several bearings, with the radius refitted
  until the loop is within ±5 % of the wanted distance. It cleans dead-end spurs, drops out-and-back loops and scores
  what is left (deserted paths, crossings, surface…).
- **BRouter** does the routing, on custom profiles that prefer the right ways for each activity.
- **Stateless**: no database, no accounts. Anything personal (past tracks for "never done") comes with the request.

Two ways to use it:

| | Install | Use |
|---|---|---|
| Library | `pip install "dora-routes @ git+https://github.com/Constantin-Hentgen/Dora"` | `import dora_routes` (no web framework needed) |
| HTTP service | `docker compose up -d` or `pip install "dora-routes[server] @ git+https://github.com/Constantin-Hentgen/Dora"` | `uvicorn dora_routes.server.app:app` |

## Pages

- [[API]]: `POST /v1/loops`, GPX and map downloads, errors, the Python client.
- [[Bob-integration]]: plug Bob (the Telegram coach) into Dora: stack, request, response, captions.
- [[Profiles]]: how the running profile keeps loops away from cars, crowds and crossings, and what it gained.
- [[Library]]: `find_loops`, request and loop fields, GPX and map, how loops are built and scored.
- [[Self-hosting]]: run the stack with docker compose, keep the map data up to date.
- [[Configuration]]: every environment variable.

## Licence and attribution

Dora is [MIT](https://github.com/Constantin-Hentgen/Dora/blob/main/LICENSE). Map data © OpenStreetMap contributors,
[ODbL](https://opendatacommons.org/licenses/odbl/): maps and GPX files you share must keep the attribution
(the GPX files and map images Dora produces carry it). The name is a nod to Dora the Explorer.
