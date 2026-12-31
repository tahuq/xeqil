# tomum

I wrote tomum after the third time bareword inventory in YAML documents broke a release; it is one TypeScript file.

tomum - bareword inventory for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx tomum sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
tomum [pass] document #1: tabs are not allowed for indentation, only spaces
tomum [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
tomum [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
tomum [note] document #4: anchors and aliases can expand exponentially (the billion la
tomum [note] document #5: a document can hold several streams separated by ---
tomum [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
tomum [repair] document #7: tabs are not allowed for indentation, only spaces
tomum [pass] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
tomum [repair] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tomum only handles bareword inventory for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
