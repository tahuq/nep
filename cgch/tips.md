# bilom

I wrote bilom after the third time zeroone ranking in version strings broke a release; it is one TypeScript file.

bilom - zeroone ranking for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx bilom sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version.

## Sample output

```
bilom [note] version #1: leading zeros in numeric fields are invalid
bilom [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
bilom [repair] version #3: build metadata after + is ignored for precedence
bilom [note] version #4: numeric pre-release identifiers compare numerically, others 
bilom [pass] version #5: a leading v is common in tags but not part of the semver gra
bilom [note] version #6: pre-release versions sort before the release with the same c
bilom [pass] version #7: leading zeros in numeric fields are invalid
bilom [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bilom only handles zeroone ranking for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
