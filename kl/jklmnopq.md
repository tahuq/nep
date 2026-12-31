# liroh

liroh checks Dockerfiles for stdin survey problems and prints a short, stable report you can diff in CI.

liroh - stdin survey for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/nep/releases) and [wiki](https://github.com/tahuq/nep/wiki)

## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/nep
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m liroh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
liroh [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
liroh [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
liroh [note] instruction #3: build arguments declared before FROM are only visible to FRO
liroh [pass] instruction #4: the latest tag is mutable and breaks reproducible builds
liroh [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
liroh [pass] instruction #6: a .dockerignore file controls what reaches the build context
liroh [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
liroh [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
liroh [note] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
