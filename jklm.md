# povaj

I wrote povaj after the third time apca sweep in color values broke a release; it is one Python file.

povaj - apca sweep for color values, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m povaj sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
povaj [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
povaj [repair] color #2: alpha may be written as 0-1 or as a percentage
povaj [repair] color #3: named CSS colors differ slightly from X11 names with the sam
povaj [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
povaj [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
povaj [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
povaj [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
povaj [pass] color #8: alpha may be written as 0-1 or as a percentage
povaj [repair] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

povaj only handles apca sweep for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
