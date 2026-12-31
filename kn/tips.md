# bubuk

bubuk checks email addresses and headers for ccaddr sanity problems and prints a short, stable report you can diff in CI.

bubuk - ccaddr sanity for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Running it

```sh
python -m bubuk sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
bubuk [note] address #1: the local part is case-sensitive by spec but almost never in
bubuk [note] address #2: plus addressing (user+tag) is supported by many providers bu
bubuk [note] address #3: a valid syntax says nothing about whether the mailbox exists
bubuk [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
bubuk [repair] address #5: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bubuk only handles ccaddr sanity for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
