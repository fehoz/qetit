# qakiz

qakiz checks dates and durations for gmt review problems and prints a short, stable report you can diff in CI.

qakiz - gmt review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qakiz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
qakiz [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
qakiz [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
qakiz [repair] timestamp #3: adding a month to January 31 has no single right answer
qakiz [repair] timestamp #4: the IANA time zone database changes several times a year
qakiz [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
qakiz [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
qakiz [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
qakiz [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
qakiz [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
