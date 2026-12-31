# focaw

focaw is a TypeScript utility that inspects version strings for skip verdict issues and returns a precise exit code.

focaw - skip verdict for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx focaw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
focaw [pass] version #1: pre-release versions sort before the release with the same c
focaw [pass] version #2: build metadata after + is ignored for precedence
focaw [repair] version #3: leading zeros in numeric fields are invalid
focaw [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
focaw [note] version #5: numeric pre-release identifiers compare numerically, others 
focaw [pass] version #6: a leading v is common in tags but not part of the semver gra
focaw [note] version #7: pre-release versions sort before the release with the same c
focaw [note] version #8: build metadata after + is ignored for precedence
focaw [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

focaw only handles skip verdict for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
