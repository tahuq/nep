# lenam

lenam exists because xrange rubric on version strings kept going wrong in our scripts.

lenam - xrange rubric for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lenam sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
lenam [note] version #1: pre-release versions sort before the release with the same c
lenam [repair] version #2: build metadata after + is ignored for precedence
lenam [note] version #3: leading zeros in numeric fields are invalid
lenam [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
lenam [pass] version #5: numeric pre-release identifiers compare numerically, others 
lenam [pass] version #6: a leading v is common in tags but not part of the semver gra
lenam [repair] version #7: pre-release versions sort before the release with the same c
lenam [note] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
