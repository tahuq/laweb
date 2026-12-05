# Using laweb

This usage guide shows how to run laweb on calendar files, from a one-off rdate score check to a step in a CI job.

```sh
npx laweb sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
