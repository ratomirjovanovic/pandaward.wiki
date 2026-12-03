# Taint engine

> On `main`, in the next release after 0.2.15. Released binaries up to 0.2.15 do not have it.

PandaWard has its own taint engine for JavaScript, TypeScript, Python and Java, written in Go with its own parsers. It needs no other tool and sends nothing anywhere. It runs as the adapter `builtin-taint` and is on by default; `scan.taint_engine: false` in [[Configuration]] turns it off.

## What it follows in JavaScript and TypeScript

It follows data from a **source** to a **sink** and reports the path, step by step, in each finding.

- **Sources**: request objects and route handler parameters (Express, Koa `ctx`, Fastify, Next.js route handlers, `http.createServer`, Lambda `event`), messages from sockets and archive entries, browser globals an attacker controls (`location.hash`, `location.search`, `document.referrer`, `window.name`) and, in a published npm package, the parameters of exported functions.
- **Sources**, continued: a language model's reply wherever it is read (`completion.choices[0].message.content`, `message.content[0].text`, `output_text`).
- **Sinks**: shell commands, `eval` and `Function`, file paths, SQL text, HTML output (server responses, `innerHTML`, jQuery), server-side requests (SSRF) and redirects.
- **What is not HTML** (0.2.21, #626): Express `res.send` of an ORM read result, a list, a Buffer or a file read without an encoding is sent as JSON or octet-stream, and so is anything after a constant plain content type (JSON, text, binary) or `res.attachment()` on every path. A type set to HTML, XML or a variable on any path keeps the finding, and a field read or string built from a row is text again. A spread of props of unknown shape counts as `dangerouslySetInnerHTML` only on a host element, not on a component.
- **Sanitizers and guards**: escape functions, `path.basename`, checks that leave the function on bad input, `..` checks before a file path, host checks before a redirect. Sources, sinks and sanitizers are data in [`rules/taint/javascript.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/javascript.yaml).

Data is followed through variables, object fields, arrays (`push`, `join`), template strings, branches and loops, callbacks, calls between the functions of a file (each function gets a summary of which parameters reach which sinks and what it returns) and imports between the files of a project, including tsconfig path aliases. A function from another module that the engine cannot see counts as returning a value the code chose for redirects and requests (`localized(path)`), except decoders and query string parsers such as `decodeURIComponent` and `querystring.parse`, which return the attacker's text.

## Python

Python files are parsed by PandaWard's own Python 3.12 and 3.13 parser and lowered to a language-independent intermediate representation: each function becomes a control flow graph, and `and`, `or` and `not` become branches. The analysis runs to a fixpoint over each function, so loops are exact, not unrolled.

- **Sources**: Flask and Quart request attributes (`request.args`, `form`, `cookies`, `headers`, `data`, `json`, `files`, `query_string`, ...), Django and Django REST framework request parameters (`request.GET`, `POST`, `COOKIES`, `META`, `body`, `query_params`), `input()`, and the parameters of route handlers (`@app.route`, `@app.get`, ...), except those typed `<int:id>` or annotated `int`.
- **Sinks**: shell commands (`os.system`, `subprocess` with `shell=True` or `["sh", "-c", cmd]`), `eval`, `exec` and `compile`, deserialization (`pickle`, `yaml.load` without a safe loader, `marshal`), file paths (`open`, `os` and `shutil` functions, `pathlib.Path` methods), SQL text (`execute`, `sqlalchemy.text`, Django `raw`), LDAP filters, XPath queries, XML parsed with external entities turned on, redirects, server-side requests (`requests`, `urlopen`, `httpx`), the session, and HTML a Flask view returns or `render_template_string` renders.
- **Values it tracks**: constants (`7 * 18 + num > 200`, `"ABC"[1]`, `match` on a constant), dict keys, list positions through `append`, `insert` and `pop`, `ConfigParser` sections and keys, imports and the classes of objects.
- **Guards**: `'..' in x`, a resolved path checked with `startswith`, a value checked to be one quoted string literal before `eval`, `urlparse(x).netloc` in an allowlist, `x.replace("'", ...)`, `x.isalnum()` and similar checks, and `x in [constants]`.
- **Weak cryptography**: a predictable `random` value that reaches the session, a cookie or a name for a secret; an MD5 or SHA-1 digest stored as a password; `set_cookie` with `secure=False` or `httponly=False`.
- **Checks in helpers**: a helper of the project that returns nothing and raises on what it rejects (`check_access_permission(path)`) checks its arguments; Django's `url_has_allowed_host_and_scheme` and werkzeug's `safe_join` count too.
- **Calls**: a call of a function, class or method of the project, in the same file or another module, is analyzed with the actual arguments. So a request a wrapper class keeps in `self`, a helper that escapes by an allowlist of characters and a sink a helper reaches with what its caller passes are followed; the finding names the steps in each file. A lookup such as `Model.query.filter_by(id=x).first()` returns the database's data, not the key. When the code returns unless a row was found by `x` (`if not row: return`, `first_or_404()`), a file path built from `x` itself is reported as a low-severity hypothesis instead of a high finding: `x` equals a stored key, but a match is equality under the database's comparison, so the path should still be built from the row's field (#625, 0.2.21).
- **Text only**: a redirect, a session entry or a returned page counts only when the input reaches it as text, not as an object a helper the engine cannot see built from it (`redirect(url_for(..., next=x))`, `make_json_response(...)`).

Sources, sinks, sanitizers and guards are data in [`rules/taint/python.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/python.yaml). Test files are not analyzed on their own. In the Python files it analyzes, the engine replaces the bundled Semgrep rules for the same weaknesses (listed under `supersedes`), which on real code mostly added false positives; the TLS verification and template injection rules stay. Deserialization (`pickle`, `yaml.load`) is reported for any input the engine cannot show to come from constants: request data with its flow, anything else as a hypothesis.

## Java

Java files are parsed by PandaWard's own Java 21 parser and lowered to the same intermediate representation as Python. Each class is analyzed as a module named after it, declared types give values their classes (through imports, star imports and the file's package), and calls of the project's methods, constructors and inner classes are followed with their arguments.

- **Sources**: servlet request parameters, headers, cookies, the query string and the body; Spring MVC and JAX-RS parameters (`@RequestParam`, `@PathVariable`, `@RequestHeader`, `@QueryParam`, ...), except numbers.
- **Sinks**: SQL (JDBC `Statement` and `prepareStatement` with built text, Spring `JdbcTemplate`, JPA, Hibernate), OS commands (`Runtime.exec`, `ProcessBuilder`), file paths (`File`, streams, `java.nio.file`), LDAP and XPath queries, the session, and the HTTP response's writer and stream (a `PrintWriter` to a file is not the page).
- **Weak cryptography**: MD5 and SHA-1 digests and DES, 3DES, RC2, RC4, Blowfish or ECB ciphers, also when the algorithm name comes from the project's `.properties` files; `java.util.Random` values stored in a cookie or the session under a name for a secret; `setSecure(false)`.
- **Values it tracks**: lists, maps and `StringBuilder`, constant arithmetic and string methods (`"ABC".charAt(1)` decides a `switch`), and the classes methods return.

Sources, sinks and sanitizers (ESAPI, commons-lang, Spring `HtmlUtils`, the OWASP Encoder) are data in [`rules/taint/java.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/java.yaml). In Java files the engine replaces the bundled Semgrep rules for those weaknesses; the SSRF and deserialization rules stay.

- **Regular expressions that backtrack catastrophically (ReDoS, CWE-1333)**: found by the ambiguity of the pattern's automaton, not by patterns. Nested quantifiers and overlapping alternatives (`^(a+)+$`, `^(\w+\s?)*$`) are reported in any JavaScript or TypeScript file, quadratic ones (`/ *, */`) in libraries, where the caller chooses the text. A pattern that succeeds at its first match, such as `^(a+)+`, is not reported. Loops that run a bounded number of times (a counted repetition `{m,n}` with an upper bound of at most 256) do work that does not grow with the input, so a pattern whose only ambiguity is in such loops is not reported: a fix that bounds the loops, such as moment's `{0,256}` for CVE-2017-18214, is a fix. Exponential ambiguity and larger bounds are still reported.
- **The AST engine**: JavaScript and TypeScript now run on the same IR engine as Python and Java. The earlier AST engine stays available with `PANDAWARD_JS_ENGINE=jsflow`.

## Shapes without a source (JavaScript)

Some weaknesses are found by their shape, since the input comes from whatever a caller passes:

- **Prototype pollution**: a recursive merge or a walk along a key path that writes `target[key]` without skipping `__proto__` and `constructor`, also when the merge is split over a function and a helper (`mixinDeep` and `mixin`) or the walk writes after its loop.
- **Incomplete escaping**: a string `replace` that changes only the first match, or a one-pass removal of `../`, `<script` or `<!--`.
- **URL scheme checks** that reject `javascript:` but not `data:`.

## Which files it reads

The project's inventory, with the default excludes. Node.js scripts directly in a `bin` directory next to a `package.json` (`bin/www`, `bin/cli.js`, also without an extension when they start with `#!/usr/bin/env node`) are read, although `bin` is excluded for .NET and Go build output.

## How good it is

Measured on every change on the OpenSSF CVE Benchmark (real CVEs in JavaScript and TypeScript projects) and on the OWASP Benchmarks for Python and Java, where it scores 1.000 alone, with no other analyzer installed, in every category of both; see [[Benchmark and Self-Test]] and [pandaward.dev/benchmarks](https://pandaward.dev/benchmarks/). On pgAdmin 4 it reports 17 flows, among them the `eval` fixed as CVE-2025-2945. Each false positive found on real code becomes a test case. On Java code it was checked on Spring PetClinic (no finding), the Adyen Java SDK (none) and WebGoat, where its 19 findings are the application's intentionally vulnerable lessons.

## Go

Go files are parsed with the standard library parser and lowered to the same IR. A directory is one package: each file is a module that imports the package-level names of its siblings, and a package of the project is imported by its path from `go.mod`, so flows cross files and packages. Library types come from the declared types of parameters and a small table for the fields of `net/http`. Sources are the request of net/http, gin, echo, fiber, chi and gorilla/mux (not environment variables); sinks are commands, SQL, file paths, redirects, SSRF, HTML and template parsing. Guards include a function or method of the project that returns true only after comparing a parameter with data of the program (`==` or `strings.EqualFold` against a value that no parameter feeds): after `if !p.originInScope(host) { return }` the host is checked, so a scope check before an outgoing request is not reported as SSRF. A predicate that ignores its argument, compares it with another value of the request or whose false branch does not end the handler is not a guard. The number conversions of `spf13/cast` (`cast.ToUint64` and the like) are sanitizers, and the typed conditions of gorm-gen (`q.ID.Eq(v)`) are not SQL text (#619, 0.2.20); `cast.ToString` is not a sanitizer. The predicate guard is in 0.2.19 (#607). Known gaps: methods are found only in the file of their type, build tags are ignored, and `http.Redirect` of a path built from the request is reported although net/http cleans it. Specification: [`rules/taint/go.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/go.yaml).

## PHP (experimental)

PHP files are lexed and parsed by PandaWard's own front end (superglobals, interpolation, heredoc, classes, closures, templates) and lowered to the IR. Each file is analyzed alone: an `include` is a sink and is not followed, so output that another file prints is not found (DVWA builds `$html` in a module and prints it in `index.php`). On DVWA all 168 files parse and 40 flows are reported; two false positives on the safe level are known. Specification: [`rules/taint/php.yaml`](https://github.com/ratomirjovanovic/pandaward/blob/main/rules/taint/php.yaml).

## Languages and what is next

Data flow analysis covers JavaScript, TypeScript, Python, Java and Go in the 0.2.18 release (Go: 29 of 32 references located on Snyk VulnBench 2.0 before any change made after looking at it, see [[Benchmark and Self-Test]]), and PHP as an experimental front end (one file at a time, with includes followed where the path can be resolved; 12 of 91 advisory fix commits located in an independent measurement). Other languages get inventory, secrets, dependency checks and the bundled Semgrep or Opengrep rules, and nothing more is claimed for them. Planned, each only once measured: C#, Rust, Ruby, Kotlin, C and C++, every one with its own parser, lowering to the shared IR, a rule spec and a public benchmark. See the roadmap on [pandaward.dev](https://pandaward.dev/#roadmap).
