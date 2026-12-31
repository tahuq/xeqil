# jixax

I wrote jixax after the third time pint survey in measured quantities broke a release; it is one TypeScript file.

jixax - pint survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx jixax sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
jixax [note] quantity #1: the abbreviation m can mean metre or minute depending on con
jixax [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
jixax [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
jixax [note] quantity #4: dimensionless ratios still need a stated base to compare
jixax [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
jixax [note] quantity #6: floating-point rounding makes repeated unit conversion drift
jixax [note] quantity #7: the abbreviation m can mean metre or minute depending on con
jixax [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
jixax [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jixax only handles pint survey for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
