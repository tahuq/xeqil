# jabef

jabef exists because privileged metrics on Dockerfiles kept going wrong in our scripts.

jabef - privileged metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m jabef sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
jabef [note] instruction #1: build arguments declared before FROM are only visible to FRO
jabef [note] instruction #2: the latest tag is mutable and breaks reproducible builds
jabef [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
jabef [pass] instruction #4: a .dockerignore file controls what reaches the build context
jabef [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
jabef [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
jabef [note] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jabef only handles privileged metrics for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

jabef only handles privileged metrics for Dockerfiles. Anything else is left to other tools.
