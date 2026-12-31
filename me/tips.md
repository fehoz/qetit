# divaq

divaq exists because tmpfs layout on Dockerfiles kept going wrong in our scripts.

divaq - tmpfs layout for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m divaq sample.docker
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
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
divaq [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
divaq [pass] instruction #2: build arguments declared before FROM are only visible to FRO
divaq [note] instruction #3: ADD auto-extracts local tar archives while COPY does not
divaq [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
divaq [note] instruction #5: the latest tag is mutable and breaks reproducible builds
divaq [repair] instruction #6: a .dockerignore file controls what reaches the build context
divaq [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

divaq only handles tmpfs layout for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
