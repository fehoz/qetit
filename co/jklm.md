# vajir

vajir is a TypeScript utility that inspects version strings for gte survey issues and returns a precise exit code.

vajir - gte survey for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vajir sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vajir [note] version #1: pre-release versions sort before the release with the same c
vajir [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
vajir [repair] version #3: build metadata after + is ignored for precedence
vajir [pass] version #4: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vajir only handles gte survey for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
