# mebep

mebep checks TOML files for exponent glance problems and prints a short, stable report you can diff in CI.

mebep - exponent glance for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mebep sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
mebep [note] table #1: integers are 64-bit, so larger values must be strings
mebep [pass] table #2: local date-times carry no offset and are easy to misread as 
mebep [repair] table #3: a table cannot be defined twice, even with the same keys
mebep [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
mebep [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
mebep [repair] table #6: dotted keys and table headers can define the same table in c
mebep [repair] table #7: integers are 64-bit, so larger values must be strings
mebep [repair] table #8: local date-times carry no offset and are easy to misread as 
mebep [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
