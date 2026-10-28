# Configuration

`.pensec/config.yaml` (schema v1):

```yaml
schema_version: 1
project:
  name: my-app
profile: local-passive          # the only allowed default profile
inventory:
  exclude: [node_modules, vendor, dist, build, .git, .next, target, .venv, .pensec, .terraform]
  max_file_bytes: 2097152       # 2 MiB; larger files are listed as gaps
  max_files: 200000
scan:
  max_duration_minutes: 45
  adapter_timeout_seconds: 600
  fail_on_adapter_error: true
  allow_tool_network: false     # lets optional scanners fetch advisory data; never targets
  semgrep_config: ""            # local rules path, or a registry pack with allow_tool_network
  adapters: [builtin-inventory, builtin-secrets, builtin-code, builtin-cicd, builtin-infra,
             builtin-supply, builtin-mobile, gitleaks, semgrep, osv-scanner, trivy]
report:
  formats: [html, markdown, json, sarif]
  include_untested: true
policy:
  ai_analysis: opt_in
```

Unknown keys are rejected, so a misspelled setting fails loudly instead of being ignored. The list of excluded directories above is shortened; `pensec init` writes the full default list.

Removing an adapter from `scan.adapters` makes its controls `BLOCKED` with the reason "disabled in config".

A local semgrep rule directory at `.pensec/semgrep/` is picked up automatically, in addition to PenSec's bundled offline rules.

The format of this file is frozen as schema v1; see [Schemas and compatibility](https://github.com/ratomirjovanovic/pensec/blob/main/docs/SCHEMAS.md).
