# jaquc

jaquc is a Python utility that inspects email addresses and headers for arc sample issues and returns a precise exit code.

jaquc - arc sample for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m jaquc sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
jaquc [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
jaquc [pass] address #2: header lines must be folded under 998 characters
jaquc [note] address #3: a valid syntax says nothing about whether the mailbox exists
jaquc [repair] address #4: display names with commas must be quoted
jaquc [pass] address #5: the local part is case-sensitive by spec but almost never in
jaquc [pass] address #6: plus addressing (user+tag) is supported by many providers bu
jaquc [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jaquc only handles arc sample for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

jaquc only handles arc sample for email addresses and headers. Anything else is left to other tools.
