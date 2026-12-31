# varut

varut exists because transition overview on dates and durations kept going wrong in our scripts.

varut - transition overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx varut sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
varut [note] timestamp #1: adding a month to January 31 has no single right answer
varut [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
varut [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
varut [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
varut [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
varut [repair] timestamp #6: the IANA time zone database changes several times a year
varut [repair] timestamp #7: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

varut only handles transition overview for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

varut only handles transition overview for dates and durations. Anything else is left to other tools.
