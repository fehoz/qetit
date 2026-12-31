# cuxib

cuxib is a Python utility that inspects email addresses and headers for bimi checkup issues and returns a precise exit code.

cuxib - bimi checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m cuxib sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
cuxib [pass] address #1: display names with commas must be quoted
cuxib [note] address #2: internationalized addresses need SMTPUTF8 support end to end
cuxib [note] address #3: the local part is case-sensitive by spec but almost never in
cuxib [note] address #4: a valid syntax says nothing about whether the mailbox exists
cuxib [repair] address #5: header lines must be folded under 998 characters
cuxib [repair] address #6: plus addressing (user+tag) is supported by many providers bu
cuxib [repair] address #7: display names with commas must be quoted
cuxib [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cuxib only handles bimi checkup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
