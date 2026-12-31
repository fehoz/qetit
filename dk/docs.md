# zunur

I wrote zunur after the third time arrays rubric in TOML files broke a release; it is one Python file.

zunur - arrays rubric for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m zunur sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
zunur [repair] table #1: integers are 64-bit, so larger values must be strings
zunur [pass] table #2: a table cannot be defined twice, even with the same keys
zunur [repair] table #3: dotted keys and table headers can define the same table in c
zunur [pass] table #4: local date-times carry no offset and are easy to misread as 
zunur [note] table #5: inline tables cannot span multiple lines in TOML 1.0
zunur [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
zunur [repair] table #7: integers are 64-bit, so larger values must be strings
zunur [note] table #8: a table cannot be defined twice, even with the same keys
zunur [repair] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zunur only handles arrays rubric for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
