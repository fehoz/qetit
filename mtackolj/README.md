# gehak

gehak exists because gte tally on version strings kept going wrong in our scripts.

gehak - gte tally for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, leading zeros in numeric fields are invalid.

## Running it

```sh
npx gehak sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
gehak [note] version #1: numeric pre-release identifiers compare numerically, others 
gehak [repair] version #2: leading zeros in numeric fields are invalid
gehak [note] version #3: a leading v is common in tags but not part of the semver gra
gehak [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
gehak [note] version #5: pre-release versions sort before the release with the same c
gehak [note] version #6: build metadata after + is ignored for precedence
gehak [pass] version #7: numeric pre-release identifiers compare numerically, others 
gehak [pass] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gehak only handles gte tally for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
