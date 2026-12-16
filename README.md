# fanok

Lint-style button type checks for HTML pages, implemented in TypeScript with zero dependencies.

Button type checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fanok/releases) and [wiki](https://github.com/tahuq/fanok/wiki)

## The problem

Edge cases drive this project. Example one: inline event handlers block a strict content security policy. Example two: relative links resolve against the base element when one is present.

## Quick start

```sh
npx fanok sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/fanok
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers.

## Example run

```
[OK] fanok page=1 inline event handlers block a strict content security policy
[FIXABLE] fanok page=2 relative links resolve against the base element when one is 
[WARN] fanok page=3 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] fanok page=4 a canonical link only helps when it points to a reachable pa
[OK] fanok page=5 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fanok only handles button type for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
