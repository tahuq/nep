# rasoh

I wrote rasoh after the third time manifest coverage in version strings broke a release; it is one TypeScript file.

rasoh - manifest coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while pre-release versions sort before the release with the same core version.

## Running it

```sh
npx rasoh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
rasoh [pass] version #1: a leading v is common in tags but not part of the semver gra
rasoh [repair] version #2: pre-release versions sort before the release with the same c
rasoh [repair] version #3: leading zeros in numeric fields are invalid
rasoh [pass] version #4: numeric pre-release identifiers compare numerically, others 
rasoh [repair] version #5: build metadata after + is ignored for precedence
rasoh [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
rasoh [repair] version #7: a leading v is common in tags but not part of the semver gra
rasoh [repair] version #8: pre-release versions sort before the release with the same c
rasoh [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rasoh only handles manifest coverage for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
