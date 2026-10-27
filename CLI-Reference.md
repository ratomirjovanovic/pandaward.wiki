# CLI reference

Global flag on every command: `--root <dir>` (default: current directory or the nearest parent with `.pensec/`).

Exit codes: `0` ok, `1` error, `2` usage, `3` not authorized, `4` `--fail-on` threshold reached.

| Command | Flags | Description |
|---|---|---|
| `init` | `--force` | Create `.pensec/`, config and ledger; print inventory summary |
| `plan` | `--json` | Controls with planned status and reason, candidate edges, inventory gaps |
| `scan` | `--json`, `--quiet`, `--fail-on <sev>` | Passive scan |
| `retest` | same as `scan` | Changed files since last assessment, re-scan, delta |
| `status` | `--json` | Coverage, findings, stale files, blockers, next action |
| `findings` | `--all`, `--json` | List open findings |
| `findings show <ID>` | | Full finding as JSON |
| `findings add --file h.json` | | Record a hypothesis (same validation as the MCP tool) |
| `findings false-positive <ID>` | `--by`, `--note` | Close as false positive |
| `findings accept-risk <ID>` | `--by`, `--note`, `--expires YYYY-MM-DD` | Accept risk for at most one year |
| `findings reopen <ID>` | `--by`, `--note` | Reopen |
| `findings confirm <ID>` | `--by`, `--note` | Human confirmation of a hypothesis |
| `graph` | `--format text\|mermaid\|json` | Domains and edges |
| `fix-plan` | `--json` | Ordered remediation grouped by rule |
| `report` | `--format html,markdown,json,sarif,csv`, `--out <dir>` | Render reports |
| `evidence show <ev_id>` | | Print a redacted evidence record after integrity check |
| `evidence verify` | | Verify all evidence of the latest assessment |
| `events` | `--n <count>` | Recent audit events |
| `scope init` | | Write the scope template |
| `scope show` / `validate` | | Show manifest hash, targets, approval, problems |
| `scope approve` | `--by <name>`, `--hours <1-72>` | Approve the current manifest; interactive terminal only |
| `scope revoke` | | Revoke approvals |
| `test` | `--profile production-observe`, `--json` | Network header review of approved origins |
| `doctor` | `--json` | Optional scanners, versions, network needs |
| `capabilities` | `--json` | Control catalog and adapter maturity |
| `mcp` | | Serve MCP over stdio |
| `hook <name>` | | Claude Code hooks: `session-start`, `pre-tool`, `post-edit`, `pre-compact` |
| `version` | | Version and catalog version |
