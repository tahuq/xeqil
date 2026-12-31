# miqab

I wrote miqab after the third time xyz tally in color values broke a release; it is one Python file.

miqab - xyz tally for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m miqab sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
miqab [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
miqab [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
miqab [pass] color #3: named CSS colors differ slightly from X11 names with the sam
miqab [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
miqab [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
miqab [repair] color #6: alpha may be written as 0-1 or as a percentage
miqab [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
miqab [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

miqab only handles xyz tally for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

miqab only handles xyz tally for color values. Anything else is left to other tools.
