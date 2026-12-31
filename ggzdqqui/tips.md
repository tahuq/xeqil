# lanuv

lanuv is a TypeScript utility that inspects DNS records for expire lineage issues and returns a precise exit code.

lanuv - expire lineage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx lanuv sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/xeqil
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output

```
lanuv [pass] record #1: TXT records longer than 255 bytes are split into several str
lanuv [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
lanuv [note] record #3: wildcard records do not match names that exist with other ty
lanuv [repair] record #4: trailing dots make a name absolute; without one it may be co
lanuv [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
lanuv [pass] record #6: a CNAME cannot coexist with other records at the same name
lanuv [pass] record #7: TXT records longer than 255 bytes are split into several str
lanuv [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
lanuv [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lanuv only handles expire lineage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
