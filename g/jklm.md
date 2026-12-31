# cafel

cafel checks color values for invert baseline problems and prints a short, stable report you can diff in CI.

cafel - invert baseline for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m cafel sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
cafel [repair] color #1: named CSS colors differ slightly from X11 names with the sam
cafel [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
cafel [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
cafel [repair] color #4: alpha may be written as 0-1 or as a percentage
cafel [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
cafel [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
cafel [repair] color #7: named CSS colors differ slightly from X11 names with the sam
cafel [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
cafel [pass] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cafel only handles invert baseline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
