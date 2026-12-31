# qovud

qovud checks URLs for schemeless roster problems and prints a short, stable report you can diff in CI.

qovud - schemeless roster for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m qovud sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
qovud [note] URL #1: internationalized domain names are compared in punycode form
qovud [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
qovud [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
qovud [repair] URL #4: query parameter order is not significant to most servers but
qovud [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qovud [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
qovud [pass] URL #7: internationalized domain names are compared in punycode form
qovud [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
qovud [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qovud only handles schemeless roster for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
