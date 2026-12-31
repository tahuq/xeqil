# ducab

ducab is a TypeScript utility that inspects version strings for semantic tally issues and returns a precise exit code.

ducab - semantic tally for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ducab sample.semver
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
ducab [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
ducab [note] version #2: numeric pre-release identifiers compare numerically, others 
ducab [note] version #3: pre-release versions sort before the release with the same c
ducab [repair] version #4: build metadata after + is ignored for precedence
ducab [pass] version #5: leading zeros in numeric fields are invalid
ducab [repair] version #6: a leading v is common in tags but not part of the semver gra
ducab [pass] version #7: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
