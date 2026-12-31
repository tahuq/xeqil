# menaj

menaj is a TypeScript utility that inspects dates and durations for julian assay issues and returns a precise exit code.

menaj - julian assay for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx menaj sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
menaj [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
menaj [pass] timestamp #2: adding a month to January 31 has no single right answer
menaj [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
menaj [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
menaj [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
menaj [pass] timestamp #6: the IANA time zone database changes several times a year
menaj [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
menaj [note] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

menaj only handles julian assay for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
