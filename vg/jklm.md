# kozah

kozah exists because rrsig scorecard on DNS records kept going wrong in our scripts.

kozah - rrsig scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kozah sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
kozah [note] record #1: SPF allows at most 10 DNS lookups during evaluation
kozah [note] record #2: trailing dots make a name absolute; without one it may be co
kozah [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
kozah [note] record #4: a CNAME cannot coexist with other records at the same name
kozah [repair] record #5: wildcard records do not match names that exist with other ty
kozah [pass] record #6: TXT records longer than 255 bytes are split into several str
kozah [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
