# Taint engine

> On `main`, in the next release after 0.2.15. Released binaries up to 0.2.15 do not have it.

PandaWard has its own taint engine for JavaScript and TypeScript, written in Go with its own parser. It needs no other tool and sends nothing anywhere. It runs as the adapter `builtin-taint` and is on by default; `scan.taint_engine: false` in [[Configuration]] turns it off.

## What it follows

It follows data from a **source** to a **sink** and reports the path, step by step, in each finding.

- **Sources**: request objects and route handler parameters (Express, Koa `ctx`, Fastify, Next.js route handlers, `http.createServer`, Lambda `event`), messages from sockets and archive entries, browser globals an attacker controls (`location.hash`, `location.search`, `document.referrer`, `window.name`) and, in a published npm package, the parameters of exported functions.
- **Sinks**: shell commands, `eval` and `Function`, file paths, SQL text, HTML output (server responses, `innerHTML`, jQuery), server-side requests (SSRF) and redirects.
- **Sanitizers and guards**: escape functions, `path.basename`, checks that leave the function on bad input, `..` checks before a file path, host checks before a redirect. Sources, sinks and sanitizers are data in [`rules/taint/javascript.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/javascript.yaml).

Data is followed through variables, object fields, arrays (`push`, `join`), template strings, branches and loops, callbacks, calls between the functions of a file (each function gets a summary of which parameters reach which sinks and what it returns) and imports between the files of a project, including tsconfig path aliases. A function from another module that the engine cannot see counts as returning a value the code chose for redirects and requests (`localized(path)`), except decoders and query string parsers such as `decodeURIComponent` and `querystring.parse`, which return the attacker's text.

## Shapes without a source

Some weaknesses are found by their shape, since the input comes from whatever a caller passes:

- **Prototype pollution**: a recursive merge or a walk along a key path that writes `target[key]` without skipping `__proto__` and `constructor`, also when the merge is split over a function and a helper (`mixinDeep` and `mixin`) or the walk writes after its loop.
- **Incomplete escaping**: a string `replace` that changes only the first match, or a one-pass removal of `../`, `<script` or `<!--`.
- **URL scheme checks** that reject `javascript:` but not `data:`.

## Which files it reads

The project's inventory, with the default excludes. Node.js scripts directly in a `bin` directory next to a `package.json` (`bin/www`, `bin/cli.js`, also without an extension when they start with `#!/usr/bin/env node`) are read, although `bin` is excluded for .NET and Go build output.

## How good it is

Measured on every change on the OpenSSF CVE Benchmark (real CVEs in JavaScript and TypeScript projects); see [[Benchmark and Self-Test]] and [pandaward.dev/benchmarks](https://pandaward.dev/benchmarks/). Each false positive found on real code becomes a test case. It does not cover Java or Python yet; for those, the bundled Semgrep rules run on Opengrep or Semgrep (see [[Optional Scanners]]).
