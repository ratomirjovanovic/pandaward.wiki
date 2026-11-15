# Optional scanners

PandaWard uses these only if you installed them. It never downloads or installs tools.

| Adapter | Control | Network | Notes |
|---|---|---|---|
| gitleaks | E-005 | no | runs `detect --no-git --redact`; values are redacted by gitleaks and again by PandaWard. In a git repository, a hit in a file git ignores and does not track (such as `.env.local`) is listed as info and does not fail E-005 (from 0.2.9). A placeholder-shaped value (a run of sequential or repeated characters, a placeholder word, a `test_` value, a dummy JWT or a workflow `secrets.X || '...'` fallback) is also listed as info; a `service_role` JWT never is (from 0.2.10). The value is read from the reported line in memory and never stored |
| semgrep or opengrep | D-006 | only for registry packs | runs PandaWard's bundled offline rules (taint rules for Java, Python and JavaScript; see [`rules/`](https://github.com/ratomirjovanovic/pandaward/tree/main/rules)) plus `.pandaward/semgrep/` and `scan.semgrep_config`; results in test and fixture files are skipped unless `scan.semgrep_include_tests: true` (from 0.2.9); registry rules rated `confidence: LOW` are weighted down: `audit` rules are listed as info, `vuln` rules count as low at most (from 0.2.10); `--config auto` is refused because it sends project metadata; metrics are off |
| osv-scanner | I-003 | yes | queries the OSV database: sends the package names and versions from your lockfiles to api.osv.dev; needs `scan.allow_tool_network: true`, and `/pandaward:start` offers it once (from 0.2.11) |
| trivy | J-005 | yes | `trivy config` for IaC; downloads its vulnerability database and sends nothing about the project; needs `scan.allow_tool_network: true` |
| apktool | K-005 | no | decodes `.apk` files found in the project with `apktool d --no-src` (resources and manifest only, the app's code is never run) and runs the Android manifest checks on the result; needs Java |
| MobSF | K-006, L-005 | loopback only | uploads `.apk` and `.ipa` files to a MobSF server you run on this machine (`scan.mobsf_url`, API key in `MOBSF_API_KEY`), runs its static scan and reports high and warning items as hypotheses; code findings only in bundled library code are listed for review. Non-loopback URLs, proxies and redirects are refused, and the key never appears in output |

When a tool is missing, its control is `BLOCKED` with the reason. When it fails, the control is `ERROR` and the assessment is `INCOMPLETE`.

All six adapters are `implemented_unvalidated`. apktool is not exercised in CI yet. CI runs the MobSF adapter against MobSF 4.5.3 and an APK shipped in its image. CI runs the other four on every pull request against gitleaks 8.30.1, semgrep 1.182.0, osv-scanner 2.7.0 and trivy 0.76.1 on the bundled vulnerable fixture and fails when an adapter does not complete or its parser misses the expected findings. Other versions may work but are not checked. Reports of mismatches are welcome.

Check what is installed:

```sh
pandaward doctor
```

## Semgrep and Opengrep replace built-in heuristics (from 0.2.15)

When Semgrep or Opengrep completed a run, a bundled taint rule that decides the same weakness as a built-in heuristic replaces it: the rule lists the heuristics in `pandaward-supersedes`. This applies to SQL, shell, eval, deserialization, weak hash and weak random in Java and Python, and to SQL in JavaScript and TypeScript. The control reason says how many signals were replaced, and an open finding raised only by a replaced heuristic is closed with a note. Without a completed Semgrep or Opengrep run the built-in heuristics stay. `scan.semgrep_engine` picks the engine, see [[Configuration]]. With both installed, Opengrep runs (on main), because it follows taint through functions in the same file.
