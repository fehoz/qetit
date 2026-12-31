# fuwir

fuwir is a Python utility that inspects URLs for amp baseline issues and returns a precise exit code.

fuwir - amp baseline for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m fuwir sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
fuwir [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fuwir [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
fuwir [note] URL #3: default ports (80, 443) are usually dropped in canonical for
fuwir [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
fuwir [pass] URL #5: query parameter order is not significant to most servers but
fuwir [pass] URL #6: internationalized domain names are compared in punycode form
fuwir [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fuwir [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
fuwir [note] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fuwir only handles amp baseline for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
