# Claude Code plugin

## Skills

| Skill | Purpose |
|---|---|
| `/pensec:init` | Initialize and summarize the inventory |
| `/pensec:plan` | Explain the plan and suspicious N/A decisions |
| `/pensec:scan` | Passive scan with an honest summary |
| `/pensec:status` | Resume from the ledger |
| `/pensec:findings [ID]` | List or explain findings with evidence |
| `/pensec:review [domain\|triage]` | Manual-assisted review by read-only agents |
| `/pensec:fix-plan` | Remediation plan; patches only after your approval |
| `/pensec:retest` | Re-scan and delta |
| `/pensec:graph` | Cross-domain graph, optionally as mermaid |
| `/pensec:report` | Render reports |
| `/pensec:doctor` | Tool check |
| `/pensec:test` | Network test flow; only you can start it |

## Agents

All agents are read-only and record only hypotheses.

| Agent | Domains |
|---|---|
| `pensec:architect` | A: inventory gaps, trust boundaries, threat model |
| `pensec:identity` | B, C: authentication, sessions, authorization, tenant isolation |
| `pensec:api` | D, F, G, H: injection paths, webhooks, business logic, frontend sinks |
| `pensec:cloud` | I, J, N, O: supply chain, IaC, CI/CD, logging |
| `pensec:mobile` | K, L: Android and iOS static review |
| `pensec:ai` | P: prompt injection paths, tool authorization, MCP |
| `pensec:triage` | Verifies suspected findings and recommends a disposition |

## Hooks

| Event | Behavior |
|---|---|
| SessionStart | Adds a short ledger summary (latest assessment, coverage, open findings, next action) |
| PreToolUse | Asks before approvals, network tests, disposition changes, direct ledger access and manifest edits; denies edits to `.pensec/private/` |
| PostToolUse | Marks edited files as stale so coverage is not overstated |
| PreCompact | Records a checkpoint event; the ledger stays authoritative |

All hooks are silent when the project is not initialized.

## MCP tools

| Tool | Effect |
|---|---|
| `pensec_get_status` | read |
| `pensec_list_coverage_gaps` | read |
| `pensec_get_control` | read |
| `pensec_get_findings` | read |
| `pensec_get_evidence` | read, integrity checked |
| `pensec_get_graph` | read |
| `pensec_scan_passive` | local scan, writes the ledger |
| `pensec_build_report` | writes reports |
| `pensec_record_hypothesis` | records a HYPOTHESIS finding |
| `pensec_request_active_test` | explains authorization; never executes |

Arguments are validated strictly; unknown fields are rejected. Every response carries a notice that repository-derived fields are untrusted data.
