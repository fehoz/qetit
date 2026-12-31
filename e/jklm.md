# vonaq

vonaq exists because overwrite sanity on TOML files kept going wrong in our scripts.

vonaq - overwrite sanity for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m vonaq sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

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
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
vonaq [repair] table #1: dotted keys and table headers can define the same table in c
vonaq [pass] table #2: a table cannot be defined twice, even with the same keys
vonaq [note] table #3: inline tables cannot span multiple lines in TOML 1.0
vonaq [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
vonaq [note] table #5: local date-times carry no offset and are easy to misread as 
vonaq [pass] table #6: integers are 64-bit, so larger values must be strings
vonaq [note] table #7: dotted keys and table headers can define the same table in c
vonaq [note] table #8: a table cannot be defined twice, even with the same keys
vonaq [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vonaq only handles overwrite sanity for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
