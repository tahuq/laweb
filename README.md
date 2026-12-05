# laweb

Lint-style rdate score checks for calendar files, implemented in TypeScript with zero dependencies.

Rdate score checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rdate score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/laweb/releases) and [wiki](https://github.com/tahuq/laweb/wiki)

## Quick start

```sh
npx laweb sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. That alone justifies a check. Add the fact that lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/laweb
```

Zero dependencies; requires Node 20 or newer.

## Checks

- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Recurrence rules with time zones expand differently across DST changes.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times.

## Example run

```
[FIXABLE] laweb event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] laweb event=2 lines longer than 75 octets must be folded
[WARN] laweb event=3 UID collisions make clients merge unrelated events
[WARN] laweb event=4 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] laweb event=5 recurrence rules with time zones expand differently across D
[FIXABLE] laweb event=6 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
