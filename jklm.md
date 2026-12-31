# pamel

pamel checks TOML files for plussign verdict problems and prints a short, stable report you can diff in CI.

pamel - plussign verdict for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Running it

```sh
python -m pamel sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
pamel [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
pamel [repair] table #2: local date-times carry no offset and are easy to misread as 
pamel [note] table #3: a table cannot be defined twice, even with the same keys
pamel [repair] table #4: integers are 64-bit, so larger values must be strings
pamel [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
pamel [pass] table #6: dotted keys and table headers can define the same table in c
pamel [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
pamel [repair] table #8: local date-times carry no offset and are easy to misread as 
pamel [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
