# lawat

lawat is a Python utility that inspects color values for wcag lineage issues and returns a precise exit code.

lawat - wcag lineage for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m lawat sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
lawat [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
lawat [repair] color #2: alpha may be written as 0-1 or as a percentage
lawat [repair] color #3: named CSS colors differ slightly from X11 names with the sam
lawat [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
lawat [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
lawat [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
lawat [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
lawat [pass] color #8: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lawat only handles wcag lineage for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
