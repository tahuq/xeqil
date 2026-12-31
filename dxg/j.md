# wenot

I wrote wenot after the third time nanosec checkup in dates and durations broke a release; it is one TypeScript file.

wenot - nanosec checkup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx wenot sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wenot [repair] timestamp #1: adding a month to January 31 has no single right answer
wenot [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
wenot [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
wenot [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
wenot [repair] timestamp #5: the IANA time zone database changes several times a year
wenot [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
wenot [pass] timestamp #7: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wenot only handles nanosec checkup for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
