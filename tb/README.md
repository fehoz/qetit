# menuw

I wrote menuw after the third time hertz findings in measured quantities broke a release; it is one TypeScript file.

menuw - hertz findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx menuw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
menuw [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
menuw [note] quantity #2: dimensionless ratios still need a stated base to compare
menuw [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
menuw [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
menuw [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
menuw [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
menuw [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
menuw [repair] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

menuw only handles hertz findings for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
