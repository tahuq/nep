# tagiz

tagiz is a Python utility that inspects email addresses and headers for datacmd verdict issues and returns a precise exit code.

tagiz - datacmd verdict for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m tagiz sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
tagiz [repair] address #1: the local part is case-sensitive by spec but almost never in
tagiz [note] address #2: a valid syntax says nothing about whether the mailbox exists
tagiz [pass] address #3: plus addressing (user+tag) is supported by many providers bu
tagiz [note] address #4: internationalized addresses need SMTPUTF8 support end to end
tagiz [note] address #5: display names with commas must be quoted
tagiz [repair] address #6: header lines must be folded under 998 characters
tagiz [note] address #7: the local part is case-sensitive by spec but almost never in
tagiz [repair] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tagiz only handles datacmd verdict for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
