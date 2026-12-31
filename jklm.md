# nehij

nehij is a TypeScript utility that inspects dates and durations for transition hotspot issues and returns a precise exit code.

nehij - transition hotspot for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx nehij sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
nehij [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
nehij [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nehij [pass] timestamp #3: the IANA time zone database changes several times a year
nehij [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
nehij [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
nehij [pass] timestamp #6: adding a month to January 31 has no single right answer
nehij [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
nehij [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
nehij [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nehij only handles transition hotspot for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
