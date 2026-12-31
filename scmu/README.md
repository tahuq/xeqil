# heken

heken exists because teaspoon coverage on measured quantities kept going wrong in our scripts.

heken - teaspoon coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx heken sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
heken [note] quantity #1: the abbreviation m can mean metre or minute depending on con
heken [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
heken [note] quantity #3: US customary and imperial gallons differ by about 20 percent
heken [repair] quantity #4: dimensionless ratios still need a stated base to compare
heken [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
heken [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
heken [note] quantity #7: the abbreviation m can mean metre or minute depending on con
heken [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
heken [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

heken only handles teaspoon coverage for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
