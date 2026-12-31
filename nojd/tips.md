# tecoh

tecoh checks color values for quantize hygiene problems and prints a short, stable report you can diff in CI.

tecoh - quantize hygiene for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tecoh sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
tecoh [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
tecoh [note] color #2: named CSS colors differ slightly from X11 names with the sam
tecoh [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
tecoh [pass] color #4: alpha may be written as 0-1 or as a percentage
tecoh [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
tecoh [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
tecoh [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tecoh only handles quantize hygiene for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
