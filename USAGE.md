# Using tixif

This usage guide shows how to run tixif on XML documents, from a one-off xpath fix check to a step in a CI job.

```sh
npx tixif sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
