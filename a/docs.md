# zoxag

zoxag is a Python utility that inspects geographic coordinates for orthodrome survey issues and returns a precise exit code.

zoxag - orthodrome survey for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Running it

```sh
python -m zoxag sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
zoxag [pass] point #1: ring winding order matters in GeoJSON RFC 7946
zoxag [repair] point #2: polygons that cross the antimeridian need special handling
zoxag [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
zoxag [note] point #4: degrees-minutes-seconds strings use several symbol conventio
zoxag [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
zoxag [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
zoxag [repair] point #7: ring winding order matters in GeoJSON RFC 7946
zoxag [repair] point #8: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
