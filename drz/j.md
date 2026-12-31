# guqam

guqam checks DNS records for zonemd rating problems and prints a short, stable report you can diff in CI.

guqam - zonemd rating for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx guqam sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
guqam [note] record #1: trailing dots make a name absolute; without one it may be co
guqam [pass] record #2: wildcard records do not match names that exist with other ty
guqam [repair] record #3: a CNAME cannot coexist with other records at the same name
guqam [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
guqam [note] record #5: SPF allows at most 10 DNS lookups during evaluation
guqam [repair] record #6: TXT records longer than 255 bytes are split into several str
guqam [repair] record #7: trailing dots make a name absolute; without one it may be co
guqam [repair] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

guqam only handles zonemd rating for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
