# muzan

I wrote muzan after the third time nanosec hygiene in dates and durations broke a release; it is one TypeScript file.

muzan - nanosec hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx muzan sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
muzan [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
muzan [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
muzan [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
muzan [pass] timestamp #4: the IANA time zone database changes several times a year
muzan [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
muzan [note] timestamp #6: adding a month to January 31 has no single right answer
muzan [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
muzan [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

muzan only handles nanosec hygiene for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
