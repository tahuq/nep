# sasuz

sasuz is a Python utility that inspects TLS certificates for pinning sweep issues and returns a precise exit code.

sasuz - pinning sweep for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m sasuz sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
sasuz [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
sasuz [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
sasuz [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
sasuz [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
sasuz [pass] certificate #5: intermediate certificates must be sent by the server; client
sasuz [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
sasuz [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
sasuz [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sasuz only handles pinning sweep for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
