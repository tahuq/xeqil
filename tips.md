# sagix

sagix is a TypeScript utility that inspects YAML documents for shebang coverage issues and returns a precise exit code.

sagix - shebang coverage for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx sagix sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
sagix [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sagix [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sagix [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
sagix [note] document #4: anchors and aliases can expand exponentially (the billion la
sagix [pass] document #5: tabs are not allowed for indentation, only spaces
sagix [repair] document #6: a document can hold several streams separated by ---
sagix [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sagix only handles shebang coverage for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
