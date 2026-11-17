# Profiles

`[Since v0.4.0]`

A BRouter *profile* (`.brf` file) tells the router what each kind of way costs. Dora's loop generator can only choose
between the routes BRouter offers, so a profile that already dislikes cars, crowds and street crossings gives better
loops than re-ranking afterwards. Custom profiles live in [`profiles/`](https://github.com/Constantin-Hentgen/Dora/tree/main/profiles)
and are copied into the BRouter image (`brouter.Dockerfile`) next to the built-in ones. `[Changed in v0.5.0]`: they used to be bind-mounted, which does not work when Dora is added to another project's stack (see [[Bob-integration]]).

| Profile | Activity | Based on |
|---|---|---|
| `running-deserted` | running | BRouter's `hiking-mountain` |
| `hiking-trails` | hiking, walking `[Since v0.6.0]` | BRouter's `hiking-mountain` |

## running-deserted

What it costs, relative to a quiet path (cost 1):

| Way | Cost |
|---|---|
| Path, track, footway away from roads | 1 |
| Service road | 1.8 |
| Residential street | 2 |
| Pedestrian street, living street, cycleway | 2 |
| Footway that is a road's sidewalk | 1.6 |
| Path signed for bicycles too | 1.8 |
| Steps | 3 |
| Unclassified road | 2.5 |
| Tertiary road | 4 |
| Secondary | 8 |
| Primary | 12 |
| Trunk | 20 |
| Motorway | forbidden |

Besides ways:

- **Street crossings** (`highway=crossing`, traffic lights, stop signs, level crossings) cost a 60 m detour each, so
  the router walks a bit further to avoid stopping.
- **Dense towns** (BRouter's `estimated_town_class`) cost up to +0.6 more per way.
- **Waymarked hiking routes** get a slight preference.
- Only easy trails: SAC scale T1 and T2. No elevation cost.

All numbers are named values (`road_penalty_primary`, `crossing_cost`…) at the top of the file. To try other values,
edit `profiles/running-deserted.brf` and restart BRouter, which reloads it.

**The public brouter.de cannot load custom profiles.** With `BROUTER_URL=https://brouter.de/brouter`, Dora routes running
with `hiking-mountain` instead, and loops are about what v0.3.0 gave.

### Measured gain

Same code and scoring, same 12 public start points (Paris centre and parks, Versailles, Rambouillet, Fontainebleau,
Orléans, Tours, Le Mans, Reims…), 3 loops each, real OSM data with BRouter 1.7.10. `hiking-mountain` → `running-deserted`,
mean over the starts:

| Distance | Deserted | Crowded | Busy roads | Crossings per km |
|---|---|---|---|---|
| 5 km | 56 % → 65 % | 15 % → 10 % | 3 % → 2 % | 7.8 → 5.5 |
| 8 km | 53 % → 66 % | 15 % → 11 % | 3 % → 1 % | 8.0 → 4.6 |
| 15 km | 57 % → 73 % | 16 % → 10 % | 3 % → 1 % | 6.5 → 3.5 |

In central Paris crossings per km went from 12 to 6. Distance accuracy stayed the same or improved (8 km: 7 % → 5 %
mean error). Not every start improves: around Versailles and Rambouillet, the parks are mapped as service roads, so
the deserted share is a little lower. A stronger variant (crossing cost 120 m, costlier sidewalks and residential streets)
gained almost nothing more and made distances less accurate, so the milder values are kept. *Deserted* counts a footway
beside a road as car-free; the profile penalises it, the metric does not, so the real gain on busy streets is probably
a bit larger.

### Measure your own change

```sh
uv run python scripts/compare_profiles.py --before hiking-mountain --after running-deserted --km 8
```

It needs a BRouter that has both profiles and the tiles of the start points (the default list is all inside tile
`E0_N45`: Paris and the Loire/Champagne cities). It prints the same table as above.

## Adding a profile

1. Put `name.brf` in `profiles/` (start from a BRouter built-in profile, keep its licence note).
2. Nothing to register: `brouter.Dockerfile` copies every `profiles/*.brf`. Rebuild with `docker compose up -d --build`.
3. Point an `Activity` at it; a test checks the file exists.
4. Measure it with `scripts/compare_profiles.py` and put the table in the pull request.

## hiking-trails

`[Since v0.6.0]`

For the `hiking` activity (and walking, which is hiking at a slower pace). Same structure as `running-deserted`, tuned for
trails: waymarked hiking routes are strongly preferred, trails up to SAC T3 are allowed, forest tracks cost less, and
steps and street crossings cost nothing. Car roads still cost extra (tertiary 2, secondary 5, primary 9, trunk 19) but less
than for running, because a hiker may use a short quiet road to link trails. There is no elevation cost yet.

On the public brouter.de, hiking falls back to `hiking-mountain`.

### Measured gain

Same 12 start points, 3 loops each, BRouter 1.7.10. `hiking-mountain` → `hiking-trails`, mean over the starts:

| Distance | Deserted | Waymarked | Crowded | Busy roads | Distance error |
|---|---|---|---|---|---|
| 12 km | 54 % → 64 % | 21 % → 27 % | 16 % → 12 % | 3 % → 2 % | 11 % → 8 % |
| 20 km | 56 % → 65 % | 26 % → 35 % | not recorded | not recorded | 6 % → 9 % |

At 20 km the distance error is a little worse. Le Mans and Reims lose some waymarked share to unmarked paths. Compare
your own change with `scripts/compare_profiles.py --activity hiking --before hiking-mountain --after hiking-trails --km 12`.
