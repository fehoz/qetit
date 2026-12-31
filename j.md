# lameg

lameg checks email addresses and headers for eml sweep problems and prints a short, stable report you can diff in CI.

lameg - eml sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lameg sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
lameg [pass] address #1: display names with commas must be quoted
lameg [repair] address #2: a valid syntax says nothing about whether the mailbox exists
lameg [repair] address #3: header lines must be folded under 998 characters
lameg [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
lameg [note] address #5: the local part is case-sensitive by spec but almost never in
lameg [repair] address #6: plus addressing (user+tag) is supported by many providers bu
lameg [repair] address #7: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
