# nazet

nazet exists because chacha baseline on TLS certificates kept going wrong in our scripts.

nazet - chacha baseline for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nazet sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
nazet [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
nazet [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
nazet [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
nazet [pass] certificate #4: intermediate certificates must be sent by the server; client
nazet [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
nazet [note] certificate #6: public certificate lifetimes are capped and keep getting sho
nazet [repair] certificate #7: wildcards cover exactly one label, not sub-subdomains
nazet [note] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
