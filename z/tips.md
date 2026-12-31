# suwuh

suwuh exists because uri triage on DNS records kept going wrong in our scripts.

suwuh - uri triage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx suwuh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
suwuh [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
suwuh [pass] record #2: TXT records longer than 255 bytes are split into several str
suwuh [repair] record #3: trailing dots make a name absolute; without one it may be co
suwuh [pass] record #4: wildcard records do not match names that exist with other ty
suwuh [pass] record #5: a CNAME cannot coexist with other records at the same name
suwuh [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
suwuh [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
suwuh [pass] record #8: TXT records longer than 255 bytes are split into several str
suwuh [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
