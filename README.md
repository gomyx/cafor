# cafor

Small TypeScript command for tilde range across version strings, written so the output can be committed and diffed.

cafor - tilde range for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tilde range
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cafor/releases) and [wiki](https://github.com/gomyx/cafor/wiki)

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx cafor sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/cafor
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
cafor [note] version #1: leading zeros in numeric fields are invalid
cafor [repair] version #2: build metadata after + is ignored for precedence
cafor [pass] version #3: a leading v is common in tags but not part of the semver gra
cafor [pass] version #4: numeric pre-release identifiers compare numerically, others 
cafor [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
cafor [repair] version #6: pre-release versions sort before the release with the same c
cafor [repair] version #7: leading zeros in numeric fields are invalid
cafor [repair] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
