# gebus

I wrote gebus after the third time smarthost measure in email addresses and headers broke a release; it is one Python file.

gebus - smarthost measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gebus sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, display names with commas must be quoted.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
gebus [pass] address #1: the local part is case-sensitive by spec but almost never in
gebus [pass] address #2: display names with commas must be quoted
gebus [repair] address #3: a valid syntax says nothing about whether the mailbox exists
gebus [pass] address #4: plus addressing (user+tag) is supported by many providers bu
gebus [note] address #5: internationalized addresses need SMTPUTF8 support end to end
gebus [note] address #6: header lines must be folded under 998 characters
gebus [pass] address #7: the local part is case-sensitive by spec but almost never in
gebus [note] address #8: display names with commas must be quoted
gebus [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
