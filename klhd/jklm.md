# xizec

xizec exists because minttl sample on DNS records kept going wrong in our scripts.

xizec - minttl sample for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx xizec sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/qetit
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types.

## Sample output

```
xizec [repair] record #1: trailing dots make a name absolute; without one it may be co
xizec [pass] record #2: a CNAME cannot coexist with other records at the same name
xizec [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
xizec [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
xizec [note] record #5: TXT records longer than 255 bytes are split into several str
xizec [repair] record #6: wildcard records do not match names that exist with other ty
xizec [pass] record #7: trailing dots make a name absolute; without one it may be co
xizec [repair] record #8: a CNAME cannot coexist with other records at the same name
xizec [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xizec only handles minttl sample for DNS records. Anything else is left to other tools.
