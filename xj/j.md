# rutin

I wrote rutin after the third time betanum hotspot in version strings broke a release; it is one TypeScript file.

rutin - betanum hotspot for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rutin sample.semver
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
rutin [repair] version #1: numeric pre-release identifiers compare numerically, others 
rutin [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
rutin [pass] version #3: a leading v is common in tags but not part of the semver gra
rutin [repair] version #4: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rutin only handles betanum hotspot for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
