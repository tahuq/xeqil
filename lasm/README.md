# bekiv

bekiv checks measured quantities for celsius layout problems and prints a short, stable report you can diff in CI.

bekiv - celsius layout for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Running it

```sh
npx bekiv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
bekiv [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
bekiv [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
bekiv [repair] quantity #3: dimensionless ratios still need a stated base to compare
bekiv [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
bekiv [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
bekiv [note] quantity #6: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bekiv only handles celsius layout for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
