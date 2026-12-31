# diwul

diwul checks Dockerfiles for sysctl rubric problems and prints a short, stable report you can diff in CI.

diwul - sysctl rubric for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m diwul sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
diwul [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
diwul [pass] instruction #2: build arguments declared before FROM are only visible to FRO
diwul [note] instruction #3: a .dockerignore file controls what reaches the build context
diwul [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
diwul [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
diwul [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
diwul [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
diwul [note] instruction #8: build arguments declared before FROM are only visible to FRO
diwul [repair] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

diwul only handles sysctl rubric for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
