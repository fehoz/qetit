# riwum

riwum is a Python utility that inspects geographic coordinates for simplify checkup issues and returns a precise exit code.

riwum - simplify checkup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m riwum sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
riwum [pass] point #1: ring winding order matters in GeoJSON RFC 7946
riwum [note] point #2: WGS84 and web mercator coordinates look alike but are not in
riwum [note] point #3: degrees-minutes-seconds strings use several symbol conventio
riwum [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
riwum [pass] point #5: polygons that cross the antimeridian need special handling
riwum [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
riwum [repair] point #7: ring winding order matters in GeoJSON RFC 7946
riwum [note] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

riwum only handles simplify checkup for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
