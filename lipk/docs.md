# sezit

I wrote sezit after the third time bitdepth ranking in color values broke a release; it is one Python file.

sezit - bitdepth ranking for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Running it

```sh
python -m sezit sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
sezit [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
sezit [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
sezit [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
sezit [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
sezit [pass] color #5: alpha may be written as 0-1 or as a percentage
sezit [pass] color #6: named CSS colors differ slightly from X11 names with the sam
sezit [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
sezit [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
sezit [repair] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
