# mocur

mocur checks TLS certificates for rsa metrics problems and prints a short, stable report you can diff in CI.

mocur - rsa metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m mocur sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
mocur [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
mocur [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
mocur [note] certificate #3: public certificate lifetimes are capped and keep getting sho
mocur [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mocur only handles rsa metrics for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

mocur only handles rsa metrics for TLS certificates. Anything else is left to other tools.
