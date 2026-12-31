# buzim

I wrote buzim after the third time dash assay in YAML documents broke a release; it is one TypeScript file.

buzim - dash assay for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx buzim sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
buzim [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
buzim [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
buzim [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
buzim [pass] document #4: tabs are not allowed for indentation, only spaces
buzim [pass] document #5: a document can hold several streams separated by ---
buzim [note] document #6: anchors and aliases can expand exponentially (the billion la
buzim [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
buzim [repair] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
buzim [note] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

buzim only handles dash assay for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
