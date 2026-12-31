# hujih

hujih checks color values for clut assay problems and prints a short, stable report you can diff in CI.

hujih - clut assay for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hujih sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
hujih [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
hujih [pass] color #2: named CSS colors differ slightly from X11 names with the sam
hujih [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
hujih [repair] color #4: alpha may be written as 0-1 or as a percentage
hujih [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
hujih [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
hujih [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
hujih [repair] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
