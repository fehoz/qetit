# taqux

taqux checks measured quantities for newton roster problems and prints a short, stable report you can diff in CI.

taqux - newton roster for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx taqux sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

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
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
taqux [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
taqux [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
taqux [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
taqux [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
taqux [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
taqux [repair] quantity #6: dimensionless ratios still need a stated base to compare
taqux [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
taqux [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
taqux [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
