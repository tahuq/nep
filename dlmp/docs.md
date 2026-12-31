# tiqiv

tiqiv checks TLS certificates for poodle survey problems and prints a short, stable report you can diff in CI.

tiqiv - poodle survey for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m tiqiv sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
tiqiv [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
tiqiv [note] certificate #2: public certificate lifetimes are capped and keep getting sho
tiqiv [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
tiqiv [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
tiqiv [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
tiqiv [pass] certificate #6: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tiqiv only handles poodle survey for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
