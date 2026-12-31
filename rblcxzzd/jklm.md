# tifej

tifej checks TOML files for inf sample problems and prints a short, stable report you can diff in CI.

tifej - inf sample for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m tifej sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
tifej [note] table #1: a table cannot be defined twice, even with the same keys
tifej [note] table #2: inline tables cannot span multiple lines in TOML 1.0
tifej [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
tifej [note] table #4: dotted keys and table headers can define the same table in c
tifej [pass] table #5: local date-times carry no offset and are easy to misread as 
tifej [repair] table #6: integers are 64-bit, so larger values must be strings
tifej [note] table #7: a table cannot be defined twice, even with the same keys
tifej [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tifej only handles inf sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
