# tixif

Use tixif when you want xpath fix on XML documents to fail loudly in CI instead of quietly in production.

Xpath fix checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about xpath fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tixif/releases) and [wiki](https://github.com/tahuq/tixif/wiki)

## Quick start

```sh
npx tixif sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Whitespace between elements may or may not be significant. That alone justifies a check. Add the fact that namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/tixif
```

Zero dependencies; requires Node 20 or newer.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- An XML declaration's encoding must match the actual bytes.
- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[OK] tixif element=1 whitespace between elements may or may not be significant
[WARN] tixif element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] tixif element=3 external entities can read local files if the parser resolve
[WARN] tixif element=4 an XML declaration's encoding must match the actual bytes
[WARN] tixif element=5 attribute order is not significant, so canonical form needs 
[WARN] tixif element=6 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] tixif element=7 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
