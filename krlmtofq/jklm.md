# honux

honux checks color values for colorway glance problems and prints a short, stable report you can diff in CI.

honux - colorway glance for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m honux sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
honux [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
honux [repair] color #2: alpha may be written as 0-1 or as a percentage
honux [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
honux [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
honux [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
honux [pass] color #6: named CSS colors differ slightly from X11 names with the sam
honux [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
honux [note] color #8: alpha may be written as 0-1 or as a percentage
honux [pass] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

honux only handles colorway glance for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
