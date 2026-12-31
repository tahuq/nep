# fubip

fubip exists because asn1 health on TLS certificates kept going wrong in our scripts.

fubip - asn1 health for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Running it

```sh
python -m fubip sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
fubip [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
fubip [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
fubip [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
fubip [repair] certificate #4: intermediate certificates must be sent by the server; client
fubip [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
