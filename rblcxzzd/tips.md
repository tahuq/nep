# xodat

I wrote xodat after the third time kilo sample in measured quantities broke a release; it is one TypeScript file.

xodat - kilo sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx xodat sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
xodat [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
xodat [note] quantity #2: floating-point rounding makes repeated unit conversion drift
xodat [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
xodat [note] quantity #4: the abbreviation m can mean metre or minute depending on con
xodat [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
xodat [note] quantity #6: dimensionless ratios still need a stated base to compare
xodat [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
xodat [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
xodat [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xodat only handles kilo sample for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
