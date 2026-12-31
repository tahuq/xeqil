# bojan

I wrote bojan after the third time ohm metrics in measured quantities broke a release; it is one TypeScript file.

bojan - ohm metrics for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bojan sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
bojan [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
bojan [note] quantity #2: dimensionless ratios still need a stated base to compare
bojan [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
bojan [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
bojan [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
bojan [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
bojan [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
bojan [note] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
