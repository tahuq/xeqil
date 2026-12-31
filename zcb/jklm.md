# fapup

fapup checks geographic coordinates for cardinal breakdown problems and prints a short, stable report you can diff in CI.

fapup - cardinal breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Running it

```sh
python -m fapup sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
fapup [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
fapup [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
fapup [repair] point #3: ring winding order matters in GeoJSON RFC 7946
fapup [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
fapup [note] point #5: polygons that cross the antimeridian need special handling
fapup [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
fapup [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
fapup [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
fapup [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
