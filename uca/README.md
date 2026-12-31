# zoweb

zoweb exists because crlfeol checkup on TOML files kept going wrong in our scripts.

zoweb - crlfeol checkup for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zoweb sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
zoweb [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
zoweb [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
zoweb [pass] table #3: integers are 64-bit, so larger values must be strings
zoweb [repair] table #4: a table cannot be defined twice, even with the same keys
zoweb [note] table #5: dotted keys and table headers can define the same table in c
zoweb [repair] table #6: local date-times carry no offset and are easy to misread as 
zoweb [note] table #7: inline tables cannot span multiple lines in TOML 1.0
zoweb [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
zoweb [pass] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
