# Optional scanners

PenSec uses these only if you installed them. It never downloads or installs tools.

| Adapter | Control | Network | Notes |
|---|---|---|---|
| gitleaks | E-005 | no | runs `detect --no-git --redact`; values are redacted by gitleaks and again by PenSec |
| semgrep | D-006 | only for registry packs | runs PenSec's bundled offline rules (SSRF, path traversal, template injection; see [`rules/`](https://github.com/ratomirjovanovic/pensec/tree/main/rules)) plus `.pensec/semgrep/` and `scan.semgrep_config`; `--config auto` is refused because it sends project metadata; metrics are off |
| osv-scanner | I-003 | yes | queries the OSV database; needs `scan.allow_tool_network: true` |
| trivy | J-005 | yes | `trivy config` for IaC; needs `scan.allow_tool_network: true` |

When a tool is missing, its control is `BLOCKED` with the reason. When it fails, the control is `ERROR` and the assessment is `INCOMPLETE`.

All four adapters are `implemented_unvalidated`: their output parsers are written against the documented JSON formats but not yet exercised in CI against real tool output. Reports of mismatches are welcome.

Check what is installed:

```sh
pensec doctor
```
