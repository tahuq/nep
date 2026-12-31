# xehur

xehur checks TLS certificates for curve quota problems and prints a short, stable report you can diff in CI.

xehur - curve quota for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m xehur sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
xehur [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
xehur [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
xehur [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
xehur [pass] certificate #4: the subject CN is ignored by modern clients when a SAN exten
xehur [pass] certificate #5: intermediate certificates must be sent by the server; client
xehur [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
xehur [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
xehur [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
xehur [pass] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
