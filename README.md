# bivah

bivah exists because link guard on HTML pages kept going wrong in our scripts.

Link guard checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about link guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/bivah/releases) and [wiki](https://github.com/tahuq/bivah/wiki)

## Quick start

```sh
npx bivah sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: browsers repair broken markup differently than strict parsers. Example two: relative links resolve against the base element when one is present.

## Setup

```sh
npm install github:tahuq/bivah
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[OK] bivah page=1 browsers repair broken markup differently than strict parser
[WARN] bivah page=2 relative links resolve against the base element when one is 
[FIXABLE] bivah page=3 heading levels are often skipped, which hurts navigation for
[WARN] bivah page=4 inline event handlers block a strict content security policy
[OK] bivah page=5 a canonical link only helps when it points to a reachable pa
[WARN] bivah page=6 the lang attribute affects hyphenation and screen reader voi
[OK] bivah page=7 browsers repair broken markup differently than strict parser
[WARN] bivah page=8 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
