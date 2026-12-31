# bufup

bufup checks URLs for tld verdict problems and prints a short, stable report you can diff in CI.

bufup - tld verdict for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m bufup sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
bufup [note] URL #1: default ports (80, 443) are usually dropped in canonical for
bufup [repair] URL #2: internationalized domain names are compared in punycode form
bufup [note] URL #3: query parameter order is not significant to most servers but
bufup [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bufup [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
bufup [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
bufup [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
bufup [note] URL #8: internationalized domain names are compared in punycode form
bufup [pass] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bufup only handles tld verdict for URLs. Anything else is left to other tools.
