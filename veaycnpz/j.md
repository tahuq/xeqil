# somif

somif is a TypeScript utility that inspects version strings for deprecated sweep issues and returns a precise exit code.

somif - deprecated sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx somif sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, pre-release versions sort before the release with the same core version.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
somif [pass] version #1: a leading v is common in tags but not part of the semver gra
somif [note] version #2: pre-release versions sort before the release with the same c
somif [note] version #3: numeric pre-release identifiers compare numerically, others 
somif [note] version #4: leading zeros in numeric fields are invalid
somif [repair] version #5: build metadata after + is ignored for precedence
somif [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

somif only handles deprecated sweep for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
