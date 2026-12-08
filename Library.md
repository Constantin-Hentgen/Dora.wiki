# Library

`[Since v0.2.0]`

```sh
pip install "dora-routes @ git+https://github.com/Constantin-Hentgen/Dora"   # not published on PyPI
```

The library needs a BRouter to talk to: the [[Self-hosting]] stack, or any BRouter set with `BROUTER_URL` (see
[[Configuration]]). It imports no web framework.

## Find loops

```python
from dora_routes import find_loops_sync, to_gpx

result = find_loops_sync(start={"lat": 48.835, "lon": 2.44}, distance_km=8)
for i, loop in enumerate(result.loops, 1):
    print(loop.caption)
    open(f"loop-{i}.gpx", "wb").write(to_gpx(loop.points, f"Loop {i}"))
```

In async code, `await find_loops(...)` takes the same arguments. Both return a `LoopsResult` (`start`, `target_km`,
`place`, `loops`), best loop first. Fewer loops than asked, or none, come back when BRouter finds too few clean ones
within the time budget.

### Request fields

| Field | Default | Meaning |
|---|---|---|
| `start` | | `{"lat": …, "lon": …}`: start and finish. Give this or `place`. |
| `place` | | Free text, geocoded with Nominatim (`"bois de vincennes"`). Raises `PlaceNotFoundError` if unknown. |
| `end` | | `{"lat": …, "lon": …}`: a finish different from the start, for a point-to-point route of about `distance_km`. Dora returns the direct route when it is already long enough (or when the wanted distance is above 3× the direct one); otherwise 4 detours that bend left or right of the straight line. Not combinable with `pass_by` yet. Measured on real roads, see below. `[Since v0.8.0]` |
| `near` | | Where to look first when geocoding `place`. |
| `distance_km` | | Wanted length, 1–300. Give this or `duration_min`. |
| `duration_min` | | Wanted duration, turned into a distance with `pace_min_per_km` or the activity's default pace (running: 6:00 min/km, hiking: 12:00 min/km; for walking pass a slower pace). |
| `activity` | `running` | `running` (profile `running-deserted`, `[Since v0.4.0]`) or `hiking` (profile `hiking-trails`, `[Since v0.6.0]`). Walking is `hiking` with a slower `pace_min_per_km`. Dora is on foot only; cycling is out of scope. See [[Profiles]]. |
| `surface` | `mixed` | `paved`, `unpaved` or `mixed`. |
| `count` | `3` | Distinct loops wanted, 1–5. |
| `avoid_tracks` | `[]` | Past activities as encoded polylines (the Google/Strava format). Each loop then gets a `novelty`. |
| `climb_m` | | Wanted ascent (D+) in metres, 10–5000. Loops whose climb is closest come first. It only ranks the ~6 candidate loops, it does not steer the route, so a flat region still gives flat loops (see `climb_target_met`). Measured: see below. `[Since v0.7.0]` |
| `pass_by` | `[]` | Up to 4 kinds of place to pass by, best effort: `viewpoint`, `clearing`, `water`, `peak`, `picnic`, `restaurant`, `cafe`, `supermarket`, `grocery` (`[Since v0.10.0]`: any food shop). Dora looks them up in the local places index (`[Since v0.10.0]`, see [[Self-hosting]]), else with Overpass, and routes up to 4 extra loops through them. With no place in range, or when the lookup fails, you get the normal loops and no error; `places_unavailable` tells the two apart (`[Since v0.10.0]`). Opening hours are not checked. `[Since v0.7.0]` |
| `never_done` | `false` | Keep only loops with at least 80 % outside `avoid_tracks`. If none qualifies, the single most novel loop is returned; check its `novelty`. |
| `lang` | `en` | Caption language: `en` or `fr`. |

A bad request raises `pydantic.ValidationError`. You can also build a `LoopRequest` yourself and pass it.

### Loop fields

| Field | Meaning |
|---|---|
| `points` | `(lat, lon, elevation or None)` tuples. The GPX and the map are drawn from exactly these. |
| `km`, `climb_m`, `bearing` | Length of `points`, climb, and the direction the loop heads to from the start. |
| `shares.deserted` | Share on paths, tracks, bridleways and footways without designated bike traffic: no cars, no crowds. |
| `shares.calm`, `shares.busy`, `shares.crowded` | Share on small streets; on main roads; on pedestrian streets, cycleways and shared bike paths. |
| `shares.paved`, `shares.marked` | Share paved; share on waymarked hiking trails. |
| `kind` | `loop`, or `point_to_point` when `end` was given. `[Since v0.8.0]` |
| `climb_target_met` | With `climb_m` asked: whether the climb is within ±25 % of it. `[Since v0.7.0]` |
| `passes`, `pass_by_met` | Wanted places within 50 m of the path (`kind`, `name`, `lat`, `lon`), and whether every asked kind is passed. A caption gains `via <name>`. `[Since v0.7.0]` |
| `crossings`, `crossings_per_km` | Pedestrian crossings and traffic lights passed. |
| `retrace_km` | Longest stretch that runs along a part of the loop walked earlier, in km. 0 for a true loop. `[Since v0.11.1]` |
| `novelty` | Share never done before (only with `avoid_tracks` or `never_done`). |
| `caption` | One line for humans: `8.0 km · 59 % away from cars and crowds · 20 crossings · 25 m climb`. |

## GPX and map

```python
from dora_routes import render_map, to_gpx
from dora_routes.config import get_settings

gpx: bytes = to_gpx(loop.points, "Morning loop")              # GPX 1.1, elevation, OSM attribution
png: bytes = await render_map(loop.points, get_settings())     # OSM tiles, loop, "© OpenStreetMap contributors"
```

Map tiles are cached on disk for a week. The public OSM tile servers are for low volume only: set `TILE_URL` to your
own or a commercial tile server for more.

## How loops are built

1. **Triangle.** From the start, two waypoints at radius `distance / (3 × 1.25)`, 30° either side of a bearing; BRouter
   routes start → A → B → start. Streets make a loop about 25 % longer than the triangle.
2. **Bearings.** Six bearings (eight for "never done") are routed concurrently, at most 4 BRouter calls at a time.
3. **Refit.** The radius is adjusted from the measured length, up to 3 calls per bearing, until the loop is within
   ±5 %. Once two tries bracket the distance, the radius is interpolated between them.
4. **Dead-end spurs.** When a waypoint falls in a cul-de-sac, the router goes in and comes back the same way. It is
   invisible on a map but a watch would send you into it. Spurs are cut from the track (no extra routing call, up to
   3 passes for nested ones) and the distance is recomputed. A loop that still has one is never returned.
5. **Filter and rank.** Loops with over 8 % of out-and-back are dropped when alternatives exist.
   `[Since v0.11.1]` A loop must not make its distance by leaving and coming back on the same way: Dora measures the
   longest stretch that runs within 25 m of a part walked more than 300 m earlier, and drops every loop above 250 m,
   even if fewer loops than asked are left. When the start is in a dead-end, every loop shares the same way out: the
   limit is then the shortest one found plus 150 m. Before v0.11.1 a loop could leave and come back on up to 2 km of
   the same way. The rest are scored:
   deserted share first, then calm streets; busy roads, crowds, bikes and crossings per km cost points; the wanted
   surface adds its own term. Loops within ±10 % of the distance are picked before any other.
6. **Distinct.** Picked loops head in directions at least 90° apart, relaxed to 60° if that leaves too few.

The whole request has a time budget (`REQUEST_TIMEOUT_S`, 45 s): bearings still routing when it runs out are dropped.

## Live test

```sh
docker compose up -d brouter          # or any BRouter with the Paris tile
uv run --frozen python -m pytest -q -m brouter
```

## Point-to-point: measured

`[Since v0.8.0]` BRouter 1.7.10, tile `E0_N45`, 6 public starts (Paris, Versailles, Rambouillet, Fontainebleau, Orléans, Reims), finish due east, 3 routes asked per start:

| Case | Routes | Mean distance error | Within ±10 % | Backtrack |
|---|---|---|---|---|
| hiking, 5 km apart, wanted 8 km | 11 | 5 % | 10 of 11 | 0 % |
| hiking, 5 km apart, wanted 12 km | 12 | 9 % | 10 of 12 | 0 % |
| running, 8 km apart, wanted 10 km | 6 | 10 % | 3 of 6 | 0 % |
| hiking, 3 km apart, wanted 15 km | 6 | 51 % | 2 of 6 | 0 % |

When the direct route is already about the wanted length, only that route is returned. When the wanted distance is more than 3× the direct one, Dora also returns just the direct route, and its distance tells the truth (last row). One direction and one tile only were tested.

## Climb target: measured

`[Since v0.7.0]` BRouter 1.7.10, tile `E0_N45` (Paris basin, flat), hiking, 12 km, 8 public starts, 5 candidate loops each. The candidates of one start differ little (Rambouillet 20–42 m, Orléans 21–37 m, Versailles 113–160 m, Sceaux 69–219 m). Asking `climb_m` 40 gives a first loop of 97 m climb on average; asking 150 gives 115 m. So the target only picks among near-identical loops: expect it to work where the terrain offers different climbs, and not to *create* climb. `[Changed in v0.8.1]` With a climb target the distance band is ±25 % instead of ±10 %: before, a steep loop slightly too long always lost to a flat one in the band. On hilly starts (tile `E5_N45`, hiking, 12 km), Annecy with target 600 m now returns the 676 m loop (14.8 km) instead of an 86 m one; Grenoble with target 100 m returns 153 m instead of 179 m. Candidates are still only 3 to 5 per start. `[Changed in v0.9.0]` With `climb_m`, Dora tries 12 bearings (every 30°) instead of 6, so a request takes about twice as many BRouter calls (10–28 s measured, instead of 8–12 s), and the climb error is measured against at least 200 m so a small target still tells steep loops apart. First-loop climb for targets 100 / 300 / 600 m, hiking 12 km: Gérardmer 312 / 312 / 618, Annecy 86 / 488 / 488, Grenoble 179 / 375 / 549, Besançon 120 / 318 / 416. Closer to the target in 8 of 12 cases, same in 2, further in 2 (Annecy 600 m: 488 instead of 676, because the 676 m loop is 23 % too long). It still does not route towards hills: flat regions stay flat. Steering the routes towards higher terrain is not built yet.

## Places to pass by: measured

`[Since v0.10.0]` With the local index (Île-de-France), BRouter 1.7.10, hiking, 12 km, 3 loops asked. Loops passing the kind:

| Start | `viewpoint` | `grocery` |
|---|---|---|
| Versailles | 2 of 3 | 1 of 3 |
| Fontainebleau | 3 of 3 | 3 of 3 |
| Saint-Germain-en-Laye | 2 of 3 | 3 of 3 |
| Rambouillet | 0 of 3 | 2 of 3 |

1 to 6 s per request. The public Overpass servers failed repeatedly in our tests, so use the local index.
