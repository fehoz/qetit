# duhew

duhew is a Python utility that inspects URLs for sanitize rubric issues and returns a precise exit code.

duhew - sanitize rubric for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m duhew sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
duhew [note] URL #1: query parameter order is not significant to most servers but
duhew [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
duhew [note] URL #3: internationalized domain names are compared in punycode form
duhew [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
duhew [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
duhew [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

duhew only handles sanitize rubric for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
