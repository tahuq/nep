# guhij

I wrote guhij after the third time arrhdr triage in TOML files broke a release; it is one Python file.

guhij - arrhdr triage for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m guhij sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
guhij [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
guhij [repair] table #2: dotted keys and table headers can define the same table in c
guhij [repair] table #3: integers are 64-bit, so larger values must be strings
guhij [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
guhij [pass] table #5: a table cannot be defined twice, even with the same keys
guhij [pass] table #6: local date-times carry no offset and are easy to misread as 
guhij [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
guhij [pass] table #8: dotted keys and table headers can define the same table in c
guhij [note] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

guhij only handles arrhdr triage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
