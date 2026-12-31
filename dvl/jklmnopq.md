# pitiq

pitiq is a Python utility that inspects TLS certificates for x509 leak issues and returns a precise exit code.

pitiq - x509 leak for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/qetit/releases) and [wiki](https://github.com/fehoz/qetit/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m pitiq sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/qetit
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
pitiq [pass] certificate #1: intermediate certificates must be sent by the server; client
pitiq [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
pitiq [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
pitiq [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
pitiq [repair] certificate #5: clock skew on a client makes a fresh certificate look not-ye
pitiq [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
pitiq [note] certificate #7: intermediate certificates must be sent by the server; client
pitiq [repair] certificate #8: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pitiq only handles x509 leak for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
