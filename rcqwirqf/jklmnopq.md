# nuluf

nuluf checks version strings for dev findings problems and prints a short, stable report you can diff in CI.

nuluf - dev findings for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: build metadata after + is ignored for precedence. Also, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx nuluf sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
nuluf [pass] version #1: build metadata after + is ignored for precedence
nuluf [note] version #2: a leading v is common in tags but not part of the semver gra
nuluf [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
nuluf [note] version #4: numeric pre-release identifiers compare numerically, others 
nuluf [note] version #5: leading zeros in numeric fields are invalid
nuluf [pass] version #6: pre-release versions sort before the release with the same c
nuluf [note] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nuluf only handles dev findings for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
