# hedik

hedik exists because tls10 layout on TLS certificates kept going wrong in our scripts.

hedik - tls10 layout for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m hedik sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
hedik [note] certificate #1: public certificate lifetimes are capped and keep getting sho
hedik [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
hedik [pass] certificate #3: intermediate certificates must be sent by the server; client
hedik [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
hedik [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
hedik [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
hedik [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
hedik [note] certificate #8: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hedik only handles tls10 layout for TLS certificates. Anything else is left to other tools.
