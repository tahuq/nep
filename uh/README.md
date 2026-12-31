# tiwuc

tiwuc is a Python utility that inspects color values for clut sample issues and returns a precise exit code.

tiwuc - clut sample for color values, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tiwuc sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
tiwuc [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
tiwuc [note] color #2: named CSS colors differ slightly from X11 names with the sam
tiwuc [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
tiwuc [repair] color #4: alpha may be written as 0-1 or as a percentage
tiwuc [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
tiwuc [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
tiwuc [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
tiwuc [repair] color #8: named CSS colors differ slightly from X11 names with the sam
tiwuc [note] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
