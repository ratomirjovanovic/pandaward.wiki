# Claude Code plugin

Install it with `/plugin marketplace add ratomirjovanovic/pensec` and then `/plugin install pensec@pensec` (macOS, Linux) or `/plugin install pensec-windows@pensec` (Windows), and restart Claude Code. Details, updating and removal are on [[Installation]].

## Hands-free use

You do not need the commands below. Ask Claude to check the project's security (or run `/pensec:start`) and it does the rest:

1. Scans the project, has read-only specialist agents review what automation could not decide, triages the results, builds the fix plan and writes the reports, with a live checklist.
2. Asks one question at the end: fix the plan (all steps or the first N), record the triage results, install missing optional scanners, or nothing.
3. Carries out what you chose without further prompts: one fix at a time with a retest after each, disposition changes through the confirmation prompt described under [Hooks](#hooks), and fresh reports at the end.
4. Keeps watching for the rest of the session: after every turn that edits code, the Stop hook retests the changed files and Claude tells you about anything new or reopened.

What stays with you: revoking leaked secrets at the provider, confirming disposition changes in the prompt, product decisions a fix depends on, and network tests, which need a scope you approve in your own terminal ([[Network Testing]]).

Asking in your own words works for single steps too, for example "what is still untested?" or "explain finding PSEC-0007".

## Skills

| Skill | Purpose |
|---|---|
| `/pensec:start [quick\|deep]` | The whole assessment with a visible checklist, then one question about what to do next, carried out for you (see [Hands-free use](#hands-free-use)) |
| `/pensec:init` | Initialize and summarize the inventory |
| `/pensec:plan` | Explain the plan and suspicious N/A decisions |
| `/pensec:scan` | Passive scan with an honest summary |
| `/pensec:status` | Resume from the ledger |
| `/pensec:findings [ID]` | List or explain findings with evidence |
| `/pensec:review [domain\|triage]` | Manual-assisted review by read-only agents |
| `/pensec:fix-plan` | Remediation plan; asks once which steps to apply, then applies them one by one with a retest after each |
| `/pensec:retest` | Targeted re-scan of what changed, then the delta; Claude also runs it on its own after editing code |
| `/pensec:graph` | Cross-domain graph, optionally as mermaid |
| `/pensec:report` | Render reports |
| `/pensec:doctor` | Tool check |
| `/pensec:test` | Network test flow; only you can start it |
| `/pensec:feedback [PSEC-ID\|missed]` | Prepare a report about a wrong or missed finding for the PenSec project; you review and submit it |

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
| SessionStart | Adds a short ledger summary (latest assessment, coverage, open findings) and the suggested next step, which Claude offers and runs instead of asking you to type it |
| PreToolUse | Asks before approvals, network tests, disposition changes, direct ledger access and manifest edits; denies edits to `.pensec/private/` |
| PostToolUse | Marks edited files as stale so coverage is not overstated |
| Stop | After a turn that edited files, runs a changed-only passive retest (at most 40 seconds) and hands new or reopened findings back to Claude |
| PreCompact | Records a checkpoint event; the ledger stays authoritative |

All hooks are silent when the project is not initialized, and none sends network traffic.

The Stop hook is silent when nothing was edited or the retest found nothing new or reopened. If the last assessment took longer than the 40-second budget, it skips the retest and says the changed files are `STALE`; if a retest runs out of time or an adapter fails, it reports the assessment as `INCOMPLETE`. It never reports a finding as fixed unless the ledger marks it `REMEDIATED`. Turn it off with `hooks.auto_retest: false` ([[Configuration]]).

## MCP tools

| Tool | Arguments | Effect |
|---|---|---|
| `pensec_get_status` | | read |
| `pensec_list_coverage_gaps` | `domain` | read |
| `pensec_get_control` | `control_id` | read |
| `pensec_get_findings` | `status`, `confidence`, `control_id`, `limit` | read, snippets redacted |
| `pensec_get_evidence` | `evidence_id` | read, integrity checked |
| `pensec_get_graph` | `edge_id` | read |
| `pensec_list_entrypoints` | `kind`, `service`, `limit` | read: routes, GraphQL, gRPC, workers, cron with file and line |
| `pensec_scan_passive` | | local scan, writes the ledger |
| `pensec_retest` | `changed_only` (default true) | targeted re-scan of what changed, writes the ledger |
| `pensec_build_report` | `formats` | writes reports |
| `pensec_record_hypothesis` | `control_id`, `file`, `start_line`, `end_line`, `title`, `severity`, `rationale`, `fix`, `proposer` | records a HYPOTHESIS finding |
| `pensec_prepare_feedback` | `kind`, `finding_id`, `rule`, `file`, `line`, `note`, `include_path`, `include_snippet` | prepares a report and a prefilled issue link; sends nothing |
| `pensec_request_active_test` | | explains authorization; never executes |

Arguments are validated strictly; unknown fields are rejected. Every response carries a notice that repository-derived fields are untrusted data. The tool names, inputs and annotations are frozen; see [Schemas and compatibility](https://github.com/ratomirjovanovic/pensec/blob/main/docs/SCHEMAS.md).
