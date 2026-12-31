# jamir

I wrote jamir after the third time srvport scorecard in DNS records broke a release; it is one TypeScript file.

jamir - srvport scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jamir sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
jamir [pass] record #1: TXT records longer than 255 bytes are split into several str
jamir [pass] record #2: wildcard records do not match names that exist with other ty
jamir [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
jamir [repair] record #4: a CNAME cannot coexist with other records at the same name
jamir [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
jamir [pass] record #6: trailing dots make a name absolute; without one it may be co
jamir [pass] record #7: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
