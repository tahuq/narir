# narir: HTML converter

## Default limit: 8346 findings, dekoso profile

Raise it with `--max`.

narir is a small TypeScript converter for HTML pages: it reads each page, reports what it finds, and exits with a clear status code.

## Why

In practice two things go wrong: heading levels are often skipped, which hurts navigation for screen readers, and a canonical link only helps when it points to a reachable page. narir reports both instead of guessing.

## Usage

```sh
npx narir sample.txt
npx narir --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stdin", "sample.txt"]);
```

## Example report

```
narir: sample.txt:249: error - heading levels are often skipped, which hurts naviga
narir: sample.txt:339: ok - a canonical link only helps when it points to a reachable pa
narir: sample.txt:17: error - inline event handlers block a strict content s
narir: sample.txt:329: ok - the lang attribute affects hyphenation and screen reader voice
narir: sample.txt:226: ok - browsers repair broken markup differe
narir: 5 pages checked, 4 need attention
```

## Edge cases it handles

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.

## Install

```sh
npm install github:tahuq/narir
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--stdin` | read from standard input |
| `--exclude GLOB` | skip paths matching GLOB |
| `--sort` | sort findings by location before printing |
| `--json` | print findings as one JSON object per line |
| `--include GLOB` | only check paths matching GLOB |

## Configuration

```toml
[narir]
fail_on_warn = false
jobs = true
sort = true
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every page passed
- 1: at least one finding was reported
- 2: the input could not be read

## Limitations

It does not try to repair every malformed page; it reports what it cannot handle and moves on.

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. narir is for scripts and CI jobs where one small file is easier to audit.

**What about very large inputs?**
It streams one page at a time where the format allows, so memory stays roughly flat.


## Design choices

Findings are sorted so output is stable. There is no plugin system; one file does one job. Errors go to stderr and findings to stdout.

## Changelog

- 0.4.0: added a baseline file.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, warn, fix, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Run them with `npm test`.

## Notes

Relative links resolve against the base element when one is present, so narir treats that case explicitly. Browsers repair broken markup differently than strict parsers; the report says which rule fired.

## Common mistakes

- Relative links resolve against the base element when one is present; narir flags it as `error`.

## When not to use it

For one-off checks an editor plugin may be faster; narir is built for scripts and CI.
