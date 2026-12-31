# tobac

tobac exists because unstable sample on version strings kept going wrong in our scripts.

tobac - unstable sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, leading zeros in numeric fields are invalid.

## Running it

```sh
npx tobac sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
tobac [repair] version #1: a leading v is common in tags but not part of the semver gra
tobac [repair] version #2: leading zeros in numeric fields are invalid
tobac [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
tobac [repair] version #4: numeric pre-release identifiers compare numerically, others 
tobac [pass] version #5: build metadata after + is ignored for precedence
tobac [repair] version #6: pre-release versions sort before the release with the same c
tobac [repair] version #7: a leading v is common in tags but not part of the semver gra
tobac [note] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tobac only handles unstable sample for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
