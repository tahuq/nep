# ziveq

ziveq is a Python utility that inspects TLS certificates for fips metrics issues and returns a precise exit code.

ziveq - fips metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ziveq sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Motivation

The short version: the subject CN is ignored by modern clients when a SAN extension is present. Also, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
ziveq [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
ziveq [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
ziveq [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
ziveq [repair] certificate #4: intermediate certificates must be sent by the server; client
ziveq [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
ziveq [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
ziveq [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
ziveq [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
