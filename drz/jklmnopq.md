# zuhur

zuhur exists because dnsbl lineage on email addresses and headers kept going wrong in our scripts.

zuhur - dnsbl lineage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zuhur sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
zuhur [repair] address #1: the local part is case-sensitive by spec but almost never in
zuhur [repair] address #2: plus addressing (user+tag) is supported by many providers bu
zuhur [pass] address #3: a valid syntax says nothing about whether the mailbox exists
zuhur [note] address #4: display names with commas must be quoted
zuhur [pass] address #5: header lines must be folded under 998 characters
zuhur [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
zuhur [note] address #7: the local part is case-sensitive by spec but almost never in
zuhur [repair] address #8: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zuhur only handles dnsbl lineage for email addresses and headers. Anything else is left to other tools.
