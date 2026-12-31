# tiruk

tiruk checks version strings for zeroone measure problems and prints a short, stable report you can diff in CI.

tiruk - zeroone measure for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, leading zeros in numeric fields are invalid.

## Running it

```sh
npx tiruk sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
tiruk [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
tiruk [repair] version #2: leading zeros in numeric fields are invalid
tiruk [repair] version #3: build metadata after + is ignored for precedence
tiruk [repair] version #4: pre-release versions sort before the release with the same c
tiruk [note] version #5: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

tiruk only handles zeroone measure for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
