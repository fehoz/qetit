# fiduw

fiduw is a Python utility that inspects geographic coordinates for longitude grade issues and returns a precise exit code.

fiduw - longitude grade for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: GeoJSON puts longitude before latitude, the reverse of most maps. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m fiduw sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
fiduw [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
fiduw [note] point #2: WGS84 and web mercator coordinates look alike but are not in
fiduw [pass] point #3: ring winding order matters in GeoJSON RFC 7946
fiduw [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
fiduw [note] point #5: degrees-minutes-seconds strings use several symbol conventio
fiduw [repair] point #6: polygons that cross the antimeridian need special handling
fiduw [repair] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fiduw only handles longitude grade for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
