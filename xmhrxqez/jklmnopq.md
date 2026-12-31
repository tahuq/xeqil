# nilum

nilum checks YAML documents for asterisk quota problems and prints a short, stable report you can diff in CI.

nilum - asterisk quota for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nilum sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---.

## Sample output

```
nilum [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
nilum [note] document #2: anchors and aliases can expand exponentially (the billion la
nilum [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
nilum [repair] document #4: tabs are not allowed for indentation, only spaces
nilum [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
nilum [pass] document #6: a document can hold several streams separated by ---
nilum [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
