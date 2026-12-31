# papaf

papaf exists because expire metrics on DNS records kept going wrong in our scripts.

papaf - expire metrics for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx papaf sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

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
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
papaf [repair] record #1: wildcard records do not match names that exist with other ty
papaf [note] record #2: TXT records longer than 255 bytes are split into several str
papaf [pass] record #3: trailing dots make a name absolute; without one it may be co
papaf [repair] record #4: a CNAME cannot coexist with other records at the same name
papaf [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
papaf [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
papaf [repair] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

papaf only handles expire metrics for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

papaf only handles expire metrics for DNS records. Anything else is left to other tools.
