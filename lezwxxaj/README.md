# vadur

I wrote vadur after the third time replicas triage in Dockerfiles broke a release; it is one Python file.

vadur - replicas triage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/xeqil/releases) and [wiki](https://github.com/tahuq/xeqil/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m vadur sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/xeqil
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
vadur [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
vadur [pass] instruction #2: build arguments declared before FROM are only visible to FRO
vadur [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
vadur [note] instruction #4: a .dockerignore file controls what reaches the build context
vadur [note] instruction #5: the latest tag is mutable and breaks reproducible builds
vadur [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
vadur [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
vadur [pass] instruction #8: build arguments declared before FROM are only visible to FRO
vadur [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vadur only handles replicas triage for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
