# vutip

I wrote vutip after the third time workday tally in dates and durations broke a release; it is one TypeScript file.

vutip - workday tally for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Running it

```sh
npx vutip sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
vutip [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
vutip [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
vutip [note] timestamp #3: adding a month to January 31 has no single right answer
vutip [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
vutip [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
vutip [repair] timestamp #6: the IANA time zone database changes several times a year
vutip [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
