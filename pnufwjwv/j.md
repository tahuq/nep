# cihet

cihet exists because inlinecmt ranking on YAML documents kept going wrong in our scripts.

cihet - inlinecmt ranking for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Running it

```sh
npx cihet sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
cihet [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
cihet [repair] document #2: tabs are not allowed for indentation, only spaces
cihet [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
cihet [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
cihet [pass] document #5: a document can hold several streams separated by ---
cihet [note] document #6: anchors and aliases can expand exponentially (the billion la
cihet [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
cihet [repair] document #8: tabs are not allowed for indentation, only spaces
cihet [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
