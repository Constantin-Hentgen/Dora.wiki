# Bob integration

`[Since v0.5.0]` How to plug [Bob](https://github.com/Constantin-Hentgen/Bob), the Telegram running coach, into Dora in
place of `bob/routes.py`. Everything here is about the first client; any other client works the same way.

Dora does what `bob/routes.py` does today: loops around a start, spur cleaning, "never done", scoring, GPX, map, the
French captions. It returns them over HTTP, so Bob keeps only what is about Telegram (the intro lines, the album,
the session from the calendar) and Dreeve.

## 1. Add Dora and BRouter to Bob's stack

Add these services and this volume to Bob's `docker-compose.yml` (the same Portainer stack). Nothing is published on
the host: only `bob` talks to `dora`, and only `dora` talks to `brouter`. Docker Compose with BuildKit builds from the
Git URL, so the stack does not need a copy of Dora's repository.

```yaml
services:
  bob:
    # ... as today, plus:
    environment:
      DORA_URL: ${DORA_URL:-http://dora:8000}
    depends_on:
      - dora

  dora: &dora
    build: https://github.com/Constantin-Hentgen/Dora.git#v0.11.0
    image: dora:0.11.0
    restart: unless-stopped
    environment:
      BROUTER_URL: http://brouter:17777/brouter
      LOG_LEVEL: ${DORA_LOG_LEVEL:-INFO}
    volumes:
      - dora-places:/places:ro
    depends_on:
      - brouter

  brouter:
    build:
      context: https://github.com/Constantin-Hentgen/Dora.git#v0.11.0
      dockerfile: brouter.Dockerfile
      args:
        BROUTER_IMAGE: ghcr.io/abrensch/brouter@sha256:fbc2a0e47e655fb20ab0005c9f5fbc60e6e45e0997092713c1b996bc7cf01711
    image: dora-brouter:0.11.0
    restart: unless-stopped
    environment:
      MAXTHREADS: "4"
      JAVA_OPTS: -Xmx1024M -Xms128M -Xmn8M -DmaxRunningTime=60 -DuseRFCMimeType=false -DusePOSTRequests=false
    volumes:
      - dora-segments:/segments4:ro
    depends_on:
      segments:
        condition: service_healthy

  segments:   # downloads the BRouter map tiles (about 1.5 GB for France, first start only), then refreshes them
    <<: *dora
    command: ["dora-segments", "--serve", "--every", "30d"]
    depends_on: []
    healthcheck:   # replaces the image's own, which targets the API
      test: ["CMD", "dora-segments", "--check"]
      interval: 15s
      timeout: 10s
      retries: 3
      start_period: 1h
    volumes:
      - dora-segments:/segments4
    environment:
      SEGMENTS_BBOX: ${SEGMENTS_BBOX:--4.8,41.3,9.6,51.1}

volumes:
  dora-segments:
  dora-places:
```

`[Changed in v0.10.0]` For `pass_by` (viewpoints, food shops), build the places index once, then monthly, on the Docker host. The volume name carries your stack name (`docker volume ls`):

```sh
docker run --rm -v <stack>_dora-places:/places \
  -e PLACES_EXTRACT_URL=https://download.geofabrik.de/europe/france/<your-region>-latest.osm.pbf \
  dora:0.11.0 dora-places
```

Hiking is `"activity": "hiking"` in the request. This stack and command have not been tried on a real Portainer host.


- The first start takes a few minutes: `segments` downloads the tiles, then `brouter` starts, then `dora`.
- Needs about 2 GB of disk and 1.5 GB of RAM more than Bob alone.
- To upgrade Dora, change the version in the three `#vX.Y.Z` / image tags and redeploy the stack.
- `[Changed in v0.11.0]` `segments` stays up, shows as healthy and refreshes the map data every 30 days by itself:
  no wrapper script, no marker file, no manual *Recreate*. Before v0.11.0 it was a one-shot container
  (`dora-segments --ok-if-present`, `restart: "no"`, `condition: service_completed_successfully`) that showed as
  stopped, and the refresh was manual. See [[Self-hosting]].
- Variables Dora understands are in [[Configuration]]; none is required here. The map tiles come from
  tile.openstreetmap.org and places from Nominatim, both with the cache and rate limits their policies ask for.
- If you would rather keep Dora out of Bob's stack, deploy Dora's own repository as a separate stack and attach
  `bob` to its network: set `DORA_URL` to the address of that `dora` service.

**Environment variables for Bob**: `DORA_URL` (default `http://dora:8000`). That is the only one. Language comes from
Bob's existing `BOT_LANGUAGE`, sent as `lang` in each request.

## 2. The request

One call per "give me loops": `POST {DORA_URL}/v1/loops?include=gpx&include=png` with a JSON body. Replace the whole of
`routes.find_loops`, `to_gpx`, `to_map_png`, `describe` and `geocode` with it.

| Bob today | Dora field |
|---|---|
| `start` (lat, lon) | `start`: `{"lat": …, "lon": …}` |
| a place in text (`ask.query`) | `place` (and `near`: Bob's home `{"lat", "lon"}`, a preference, not a limit); Dora geocodes and returns `place.name` |
| `km` | `distance_km` |
| `count` (1 when never done, else 3) | `count` |
| `surface` = `mixte` / `route` / `nature` | `surface` = `mixed` / `paved` / `unpaved` |
| `runs` (Dreeve dicts with `encodedPolyline`) | `avoid_tracks`: list of those polyline strings |
| `never_done` | `never_done` |
| `BOT_LANGUAGE` | `lang`: `fr` or `en` |

Give exactly one of `start` or `place`. `activity` defaults to `running`.

```python
import requests

def find_loops(start=None, place=None, near=None, km=8, count=3, surface="mixte", runs=(), never_done=False, lang="fr"):
    body = {
        "distance_km": km,
        "count": count,
        "surface": {"mixte": "mixed", "route": "paved", "nature": "unpaved"}[surface],
        "never_done": never_done,
        "lang": lang,
        "avoid_tracks": [r["encodedPolyline"] for r in runs if r.get("encodedPolyline")],
    }
    if start:
        body["start"] = {"lat": start[0], "lon": start[1]}
    else:
        body["place"] = place
        if near:
            body["near"] = {"lat": near[0], "lon": near[1]}
    res = requests.post(f"{DORA_URL}/v1/loops", params={"include": ["gpx", "png"]}, json=body, timeout=60)
    if res.status_code == 404:
        return None          # "Je trouve pas « … » sur la carte"
    res.raise_for_status()   # 502/503: BRouter or the geocoder is down
    return res.json()
```

Passing the past tracks (Dreeve): `dreeve.get_all_runs()` already returns dicts with `encodedPolyline`. Send them as
`avoid_tracks` for "never done" (and for any request where each loop's `novelty` is wanted). They are not stored: Dora
is stateless and keeps nothing between requests.

## 3. The response

```jsonc
{
  "start": {"lat": 48.835, "lon": 2.44},
  "place": {"name": "Bois de Vincennes", "lat": 48.8333, "lon": 2.4333},   // null when `start` was given
  "target_km": 8.0,
  "loops": [   // best first; 0 to `count` loops (an empty list is a valid answer, HTTP 200)
    {
      "id": "k3Jx…",
      "distance_km": 8.07,
      "climb_m": 27,
      "bearing": 120.0,
      "shares": {"deserted": 0.65, "paved": 0.7, "crowded": 0.1, "busy": 0.0, "marked": 0.3},
      "crossings": 12,
      "out_and_back_m": 20,            // longest stretch walked twice, in metres [Since v0.11.1]
      "novelty": 1.0,                  // 0–1, only when `avoid_tracks` or `never_done` was given, else null
      "caption": "8,1 km · 65 % sans voitures ni foule · 12 traversées · 30 % sur sentiers balisés · 100 % jamais couru",
      "geojson": {"type": "Feature", "geometry": {"type": "LineString", "coordinates": [[2.44, 48.835, 36.0], …]}, "properties": {…}},
      "gpx_url": "http://dora:8000/v1/loops/k3Jx….gpx",
      "png_url": "http://dora:8000/v1/loops/k3Jx….png",
      "gpx_base64": "…",              // with ?include=gpx
      "png_base64": "…"               // with ?include=png
    }
  ]
}
```

Mapping to Bob's Telegram code (`bob/handlers/info.py`):

- `photos`: `InputMediaPhoto(base64.b64decode(loop["png_base64"]), caption=f"{i}. {loop['caption']}" + (" · © OpenStreetMap" if i == 1 else ""))`.
  The PNG is 800×800 and about 1 MB; Telegram recompresses it. The OpenStreetMap attribution is also drawn on the map.
- `docs`: `InputMediaDocument(base64.b64decode(loop["gpx_base64"]), filename=_("boucle-{n}-{km}km.gpx")…)`. The file name stays
  Bob's; the track name inside the GPX is `Dora · <place> · <km> km`.
- the never-done intro: `loops[0]["novelty"] < 0.8` is Bob's `NEVER_DONE_MIN` test, unchanged. If no loop is 80 % new,
  Dora returns the single most novel one, so the "Pas trouvé de boucle 100 % inédite" branch keeps working.
- an empty `loops` or a 502/503: Bob's "J'ai pas réussi à tracer de boucle là" message. A 404: the "Je trouve pas…" one.
- `place.name` replaces the name Bob got from its own geocoder.

### Captions

`caption` is the line Bob builds in `routes.describe`, in the requested language, with Bob's exact wording and its
decimal comma in French:

`8,1 km · 70 % bitume · 65 % sans voitures ni foule · 12 traversées · 30 % sur sentiers balisés · D+ 27 m · 100 % jamais couru`

- the surface part comes right after the distance and follows `surface`: `70 % bitume` for `paved`, `30 % nature` for
  `unpaved`, nothing for `mixed`;
- `1 traversée` / `12 traversées` (singular for 0 and 1 in French);
- `sur sentiers balisés` only from 15 % waymarked, `D+` only from 20 m, `jamais couru` only when a novelty was computed;
- with `lang: "en"`: `8.1 km · 65 % away from cars and crowds · 12 crossings · 30 % on waymarked trails · 27 m climb · 100 % never run`.

The loop number (`1.`) and `· © OpenStreetMap` are added by Bob, as today.

## 4. What changes in Bob, in short

1. Add `DORA_URL` and the services above to the stack.
2. Replace `bob/routes.py` by a thin function like `find_loops` above; drop BRouter/Nominatim/tile code and the
   `BROUTER_URL`-style settings it needed.
3. Keep Dreeve's `get_all_runs()` and the "never done" flow; pass `runs` as `avoid_tracks`.
4. Delete `tests/test_routes.py` cases that moved to Dora's own tests (spurs, novelty, scoring, captions) and test the
   mapping above instead.

Timing: a request takes a few seconds on a warm BRouter (about 4 s for 3 loops of 10 km measured in Paris); keep Bob's
timeout at 60 s, Dora gives up on slow bearings after `REQUEST_TIMEOUT_S` (45 s).
