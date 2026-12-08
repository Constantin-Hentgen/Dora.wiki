# HTTP API

`[Since v0.3.0]`

The API is served by the `dora` container (or `uvicorn dora_routes.server.app:app` after
`pip install "dora-routes[server] @ git+https://github.com/Constantin-Hentgen/Dora"`). The interactive OpenAPI docs are at `/docs`, the schema at `/openapi.json`.

## POST /v1/loops

Distinct loops (start = finish) of about the wanted distance, best first. The body has the same fields as the
[[Library]] request (`start` or `place`, `distance_km` or `duration_min`, `surface`, `count`, `avoid_tracks`,
`never_done`, `lang`, `climb_m`, `pass_by`, `end`…). Unknown fields are rejected.

```sh
curl -s localhost:8000/v1/loops -H 'content-type: application/json' \
  -d '{"start": {"lat": 48.835, "lon": 2.44}, "distance_km": 8, "count": 3, "lang": "fr"}'
```

```jsonc
{
  "start": {"lat": 48.835, "lon": 2.44},
  "place": null,                     // {"name", "lat", "lon"} when `place` was given
  "target_km": 8.0,
  "loops": [
    {
      "id": "k3Jx…",                 // use it in the two download URLs below
      "distance_km": 8.07,
      "climb_m": 27,
      "bearing": 120.0,              // direction the loop heads in, degrees from north
      "shares": {"deserted": 0.65, "paved": 0.7, "crowded": 0.1, "busy": 0.0, "marked": 0.3},
      "crossings": 12,
      "out_and_back_m": 20,          // longest stretch walked twice, in metres; never above 250 unless the
                                     // start is in a dead-end [Since v0.11.1]
      "novelty": null,               // 0–1 when `avoid_tracks` was given
      "kind": "loop",                // or "point_to_point" with `end` [Since v0.8.0]
      "passes": [],                  // wanted places within 50 m, with `pass_by` [Since v0.7.0]
      // top level, next to "loops": "places_unavailable": true when places could not be looked up [Since v0.10.0]
      "pass_by_met": null,           // with `pass_by`: every kind passed [Since v0.7.0]
      "climb_target_met": null,      // with `climb_m`: within ±25 % [Since v0.7.0]
      "caption": "8,1 km · 65 % sans voitures ni foule · 12 traversées · 30 % sur sentiers balisés · D+ 27 m",
      "geojson": {"type": "Feature", "geometry": {"type": "LineString", "coordinates": [[2.44, 48.835, 36.0], …]}, "properties": {…}},
      "gpx_url": "http://localhost:8000/v1/loops/k3Jx….gpx",
      "png_url": "http://localhost:8000/v1/loops/k3Jx….png",
      "gpx_base64": null,            // filled with ?include=gpx
      "png_base64": null             // filled with ?include=png
    }
  ]
}
```

- `geojson` is exactly the line in the GPX and on the map: what you see is what your watch follows.
- `?include=gpx` and/or `?include=png` (repeatable) embed the files as base64, to save a round trip. `png` is slower:
  the map is drawn during the request.
- An **empty `loops` list is a valid answer** (HTTP 200): too few clean loops were found within the time budget.

### Errors

| Status | When |
|---|---|
| `404` | `place` could not be geocoded. |
| `422` | The request is invalid; `detail` says which field. |
| `502` | BRouter (or the geocoder) is unreachable. An empty result is only reported as 502 when a health probe confirms BRouter is down. |

## GET /v1/loops/{id}.gpx and .png

Download a loop returned by `POST /v1/loops`: `application/gpx+xml` (GPX 1.1 with the OpenStreetMap attribution) or
`image/png`. The PNG is drawn on the first request and kept. Loops are kept in memory for `RESULT_TTL_S` (default
15 minutes, `RESULT_CACHE_SIZE` entries, oldest evicted first); after that the answer is `404`. There is no
database: ask again for a fresh id.

## GET /health

`200` when BRouter answers, `503` otherwise. See [[Self-hosting]].

## Python client

```python
from dora_routes import DoraClient

with DoraClient("http://localhost:8000") as dora:
    result = dora.find_loops(start={"lat": 48.835, "lon": 2.44}, distance_km=8, lang="fr")
    loop = result.loops[0]
    print(loop.caption)
    open("loop.gpx", "wb").write(dora.gpx(loop))
    open("loop.png", "wb").write(dora.png(loop))
```

`AsyncDoraClient` has the same methods, awaited. Requests are validated locally before being sent. Errors:
`PlaceNotFoundError` (404), `ServiceUnavailableError` (502/503), and `DoraError` (anything else, with `status_code`
and `detail`). The client only needs `httpx` and `pydantic`, not FastAPI.
