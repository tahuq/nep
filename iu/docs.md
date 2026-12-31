# dojij

I wrote dojij after the third time nsec3 sweep in DNS records broke a release; it is one TypeScript file.

dojij - nsec3 sweep for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx dojij sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
dojij [pass] record #1: wildcard records do not match names that exist with other ty
dojij [repair] record #2: TXT records longer than 255 bytes are split into several str
dojij [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
dojij [repair] record #4: a CNAME cannot coexist with other records at the same name
dojij [pass] record #5: trailing dots make a name absolute; without one it may be co
dojij [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
dojij [repair] record #7: wildcard records do not match names that exist with other ty
dojij [repair] record #8: TXT records longer than 255 bytes are split into several str
dojij [pass] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
