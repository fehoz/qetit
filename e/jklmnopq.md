# xowaz

I wrote xowaz after the third time userns sanity in Dockerfiles broke a release; it is one Python file.

xowaz - userns sanity for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xowaz sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
xowaz [repair] instruction #1: a .dockerignore file controls what reaches the build context
xowaz [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
xowaz [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
xowaz [repair] instruction #4: build arguments declared before FROM are only visible to FRO
xowaz [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
xowaz [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
xowaz [note] instruction #7: a .dockerignore file controls what reaches the build context
xowaz [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
xowaz [repair] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
