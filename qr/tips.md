# reguw

reguw exists because radius breakdown on geographic coordinates kept going wrong in our scripts.

reguw - radius breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m reguw sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
reguw [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
reguw [repair] point #2: ring winding order matters in GeoJSON RFC 7946
reguw [repair] point #3: polygons that cross the antimeridian need special handling
reguw [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
reguw [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
reguw [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
reguw [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

reguw only handles radius breakdown for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
