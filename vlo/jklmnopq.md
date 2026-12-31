# cacik

cacik exists because timer triage on dates and durations kept going wrong in our scripts.

cacik - timer triage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx cacik sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
cacik [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
cacik [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
cacik [repair] timestamp #3: the IANA time zone database changes several times a year
cacik [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
cacik [repair] timestamp #5: adding a month to January 31 has no single right answer
cacik [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
cacik [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
cacik [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
cacik [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cacik only handles timer triage for dates and durations. Anything else is left to other tools.
