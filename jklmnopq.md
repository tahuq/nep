# fiqoh

fiqoh checks measured quantities for volt layout problems and prints a short, stable report you can diff in CI.

fiqoh - volt layout for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Running it

```sh
npx fiqoh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/nep
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
fiqoh [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
fiqoh [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
fiqoh [repair] quantity #3: dimensionless ratios still need a stated base to compare
fiqoh [note] quantity #4: the abbreviation m can mean metre or minute depending on con
fiqoh [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
fiqoh [note] quantity #6: floating-point rounding makes repeated unit conversion drift
fiqoh [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
fiqoh [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
fiqoh [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
