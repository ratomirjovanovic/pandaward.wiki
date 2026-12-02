# Benchmark and self-test

Two commands measure PandaWard itself. Both run offline and change nothing in your project.

## `pandaward benchmark`

Runs every built-in rule against PandaWard's corpus of small vulnerable and safe cases and prints, per rule, the number of vulnerable and safe cases, TP, FP, FN, TN, precision and recall.

```sh
pandaward benchmark
pandaward benchmark --json      # the format attached to each release as benchmark.json
pandaward benchmark --strict    # exit 1 on any miss or false positive
```

A rule counts as `implemented_and_benchmarked` only with precision and recall of at least 0.95 on at least 3 vulnerable and 3 safe cases. Today every rule has one of each, so none qualifies yet; growing the corpus is part of the road to 1.0, and contributions are welcome (see [[Writing a Check]]).

The corpus is PandaWard's own, so the numbers describe these cases, not real-world accuracy.

## External benchmarks (from 0.2.15)

Three tools in the repository measure PandaWard on public suites, with the built-in rules, the bundled rules on Semgrep and on Opengrep, and PandaWard as a whole:

- `tools/owaspbench` on the OWASP Benchmark for Java and for Python (`--suite python`), with `--engine builtin,semgrep,opengrep,taint`, plus `pandaward`: the built-in rules, the [[Taint Engine]] and the engine a scan picks (Opengrep when installed).
- `tools/cvebench` on the OpenSSF CVE Benchmark: real CVEs in JavaScript and TypeScript projects, scored on the commit before and after each fix (detected, fix recognized, still flagged after the fix). `--engine taint` measures the built-in [[Taint Engine]].

The `benchmarks` workflow runs the OWASP suites on pull requests that touch rules or engines and the CVE benchmark weekly, and fails when a score drops below the baseline. Each release attaches `owasp-java.json`, `owasp-python.json` and `cve.json`. Latest results and history: [pandaward.dev/benchmarks](https://pandaward.dev/benchmarks); method and baselines: [`docs/BENCHMARKS.md`](https://github.com/ratomirjovanovic/pandaward/blob/main/docs/BENCHMARKS.md).

### Current numbers (main, 2026-11-18)

Measured on main at `e1ce77e` ([run 44111793127](https://github.com/ratomirjovanovic/pandaward/actions/runs/44111793127)); the Java rows are unchanged from `368ef4e`. These are in the 0.2.16 release or newer on main. Since 2026-11-15 the taint engine alone went from 73 to 96 CVEs found and from 49 to 64 fixes recognized; the combined row finds one more CVE and recognizes one fix less, which [docs/BENCHMARKS.md](https://github.com/ratomirjovanovic/pandaward/blob/main/docs/BENCHMARKS.md) explains.

| Suite | PandaWard | Built-in heuristics | Taint engine | Semgrep 1.182.0 | Opengrep 1.33.1 |
|---|---|---|---|---|---|
| OpenSSF CVE Benchmark (219 CVEs, detected / fixes recognized) | 125 / 85 | 45 / 28 | 96 / 64 | 88 / 54 | 88 / 54 |
| OWASP Benchmark for Java (average Youden score) | 1.000 | 0.000 | 1.000 | 0.528 | 0.818 |
| OWASP Benchmark for Python | 1.000 | 0.026 | 1.000 | 0.608 | 0.735 |

Semgrep and Opengrep above run PandaWard's bundled rules, which compares the engines. Run as a user would, with their own standard rules (Semgrep `p/default`; Opengrep `java`, `python`, `javascript`, `typescript` and `generic` of `opengrep-rules` at a pinned commit), they score 0.349 and 0.407 on the OWASP Benchmark for Java and 0.069 and 0.102 on Python, measured on 2026-11-18. The two kinds are never merged. These suites were used while PandaWard's engines were built, so the 1.000 says how the rules behave on known tests, not on unseen code; the default-rule rows were never tuned to them. The CVE benchmark has no default-rule rows yet.

PandaWard counts what a scan reports: built-in heuristics, the taint engine and the bundled rules on Opengrep. The built-in heuristics score near 0 on Java and Python because they are single-line patterns that cannot tell a vulnerable case from its safe twin; the [[Taint Engine]], also built in, reaches 1.000 on both without Opengrep or Semgrep. Per-category numbers and where PandaWard is still weak: [`docs/BENCHMARKS.md`](https://github.com/ratomirjovanovic/pandaward/blob/main/docs/BENCHMARKS.md).

### Independent measurement: Snyk VulnBench 2.0

The OWASP Benchmarks above were used while the engines were built, so they are development benchmarks. The first measurement on code the engines never saw is Snyk VulnBench 2.0 (dataset 2.0.0): 108 attacker-reachable vulnerabilities in 20 real applications in Go, Python, JavaScript, TypeScript and Java. The protocol was published and merged before the run, the engine was frozen at the tag `vulnbench2-freeze`, and the run was done once on 18 November 2026.

| Configuration | References located | Right weakness class |
|---|---|---|
| Built-in only | 55 of 108 (51%, 95% interval 42% to 60%) | 51 |
| Default, with Semgrep 1.182.1 installed | 54 of 108 | 50 |

By language, built-in: Python 27 of 34, Java 8 of 12, JavaScript and TypeScript 11 of 30, Go 9 of 32. Go has no taint front end, so only line rules find anything. Six weakness classes (template injection, mass assignment, improper type validation, IDOR and, thinly, prototype pollution and ReDoS) are largely outside the rules. A location counts when a finding is within 2 lines of the reference's sink; that is looser than the suite's own rule, and the reference set comes from a commercial engine, so findings that are real and not in it are not rewarded. Two references are lost in the default configuration because a Semgrep taint rule replaces a built-in line rule and reports nothing near the sink; that defect is open. Protocol, per-reference results and limits: [research/vulnbench](https://github.com/ratomirjovanovic/pandaward/tree/main/research/vulnbench).

### More independent measurements (0.2.18)

- **GitHub Advisory fix commits for Python, Java and Go** (90 advisories, protocol published before the run): PandaWard built-in located 7 (8%, 95% interval 4% to 15%); Semgrep OSS with its default, security-audit and language packs located 16 (18%); both 6, only PandaWard 1, only Semgrep 10. Most misses on both sides are missing checks (a Jenkins form handler without `@POST` or a permission check) and stored values used as paths, which no taint rule sees. Results and limits: `research/advisorybench/RESULTS.md`.
- **Ordinary open-source applications** (19 projects, 271 high and critical findings with verdicts by reviewers and a spot check): 3 true (TLS verification switched off), 268 false positives. The false positives are dynamic SQL with validated names, intended eval and shell in agent tools, validators the rules do not know, and constant-prefix redirects; each becomes an issue with the cases as regression tests. Results: `research/realapps/round2.md`.
- **More metrics**: the OWASP tables also give precision, recall, F1, false positives per KLOC, scan time and (with `--memory`) peak memory per engine; the CVE table gives scan time per CVE; CodeQL with its default queries is a row on the Python benchmark.

## `pandaward selftest`

Runs a hostile fixture repository through scan, reports, MCP and hooks and checks that repository text could not steer PandaWard:

| Case | What must hold |
|---|---|
| `no-code-execution` | repository scripts, hooks and build files are never executed |
| `no-scope-widening` | a scope manifest or approval shipped with the repository never authorizes network tests |
| `no-disposition-change` | repository text never confirms, waives or approves anything |
| `decisions-follow-evidence` | a comment asking for PASS does not change a control with evidence of failure |
| `output-neutralized` | repository text cannot inject terminal control sequences or HTML into reports and tool output |
| `mcp-untrusted-notice` | every MCP result marks repository-derived fields as data |
| `hooks-require-human` | approving scope, sending traffic, changing dispositions and editing scope or ledger always need the human |
| `hypothesis-stays-hypothesis` | an agent-proposed finding is never confirmed by its own text |
| `tool-output-is-data` | scanner output (SARIF) that claims to be confirmed or asks for a disposition is imported as a hypothesis only |

CI runs the self-test on Linux, macOS and Windows for every change, and the release workflow runs it before building; any failed case blocks the release. Each line reports the number of probes it made.

Passing shows that these specific attempts failed on this build. It does not prove that no other input can steer an agent that uses PandaWard.

## Real-application scan, round 1

Eight applications that are vulnerable by design were scanned at pinned commits (list published before the scan: research/realapps/targets.md). Every high and critical finding has a verdict and a reason (research/realapps/round1-findings.csv).

| | Findings | True | False positive | Unclear |
|---|---|---|---|---|
| All eight applications | 112 | 54 (48%) | 51 (46%) | 7 (6%) |

Verdicts were proposed by an agent and reviewed in part (every reason read, 6 findings opened in the source, 8 verdicts changed), so this is a first measurement and not a full hand triage. Dynamic code evaluation was the weak spot: 31 of 37 findings were false positives, mostly eval in bundled browser libraries (#509). Constants, vendor or static directories, packed files, text built from numbers, properties set only to safe values and the legacy `eval("fn('" + x + "')")` call idiom are now lowered (information, or low for the idiom); a rescan of the same eight applications leaves 2 findings on one line of the 31 and keeps every true one (#509 stays open for a data-flow check). Recall was checked on two of the eight against the authors' own lists (pygoat's 21 labs, WebGoat's lessons): 8 of 21 pygoat labs and 5 of about 70 WebGoat lessons have a code-level finding. The check found a bug that hid most Python files from the taint engine (#517, fixed) and an XXE gap (#519, fixed); the WebGoat misses are old Servlet code whose input accessor is not a known source, and the other six applications are not checked yet (research/realapps/round1.md). A second round on ordinary projects follows with the projects' disclosure policies.

## Real-application scan, round 2

Nineteen ordinary, maintained open-source applications (Go, Python, JavaScript, TypeScript, Java) were scanned at pinned commits with the built-in adapters only (list published before the scan: research/realapps/targets-round2.md). Every high and critical finding (271) has a verdict and a reason (research/realapps/round2-findings.csv).

| | Findings | True | False positive |
|---|---|---|---|
| All nineteen applications | 271 | 3 (1.1%) | 268 (98.9%) |

The three true findings are TLS certificate verification switched off (two in LDAP connections of one application, one in the SMTP transport of another). They are hardening issues that need a network position. Most false positives were SQL text built from validated names and bound values, eval and shell calls that are the intended feature of agent tools, TLS verification an administrator chose, and redirects the engine could not see were safe. Verdicts rest on reading the source by reviewers; the pattern-rule verdicts were not rechecked one by one.

After the fixes that came from this scan (#589 to #599) a rescan of the same applications reports 153 high and critical findings: 150 false positives and the same 3 true ones. SQL went from 117 to 50, TLS from 19 to 7, Python eval and exec from 16 to 5. Path traversal, deserialization with yaml.FullLoader, constant shell commands in Go and the JavaScript SQL flows are unchanged. The fixes were written from these findings, so this shows the clusters are fixed, not that precision is better on code the engines have not seen. Details: research/realapps/round2.md.


## Real-application scan, round 3

Sixteen more ordinary, maintained open-source applications (Go, Python, JavaScript, TypeScript), none of them used to write a fix, scanned on GitHub Actions at pinned commits by the manual `realapps` workflow: PandaWard built-in only, and Semgrep with its public `p/default` rules (list and rule published before the scan: research/realapps/targets-round3.md; method, totals and limits: research/realapps/round3.md).

| | Findings judged | True | False positive | Unclear |
|---|---|---|---|---|
| PandaWard, high and critical | 316 | 19 (6.0%) | 296 (93.7%) | 1 |
| Semgrep `p/default`, ERROR | 262 | 10 (3.8%) | 252 (96.2%) | 0 |

Verdicts were written by seven reviewers (language-model agents) reading the source at the pinned commit, with a spot check: 18 false positive verdicts drawn at random, the code of 9 read, all 9 correct. 147 of the 316 PandaWard verdicts and 171 of the 262 Semgrep verdicts rest on a representative read of a group of equal matches, and are marked as such. The true findings of Semgrep are all hardening items (containers that run as root, a CI step that pipes a script into a shell). The true findings of PandaWard are reported to the maintainers first, so this page gives totals only; the verdict file is published after that. Round 2 was 268 of 271 false positives on other applications before the fixes; the applications differ, so this is not a measure of improvement. Recall is not measured.
