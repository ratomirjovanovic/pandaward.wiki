# PenSec documentation

PenSec is a local, evidence-based application security assessment engine. It runs as a Go CLI and as a Claude Code plugin. It is passive by default, keeps a ledger of what it checked and how, and reports undecided controls as plainly as failed ones.

## Start here

- [[Installation]]: build the CLI, install the Claude Code plugin
- [[Quick Start]]: first scan in five minutes
- [[Safety Model]]: what PenSec will and will not do on your machine and network

## Using PenSec

- [[CLI Reference]]
- [[Claude Code Plugin]]: skills, agents, hooks, MCP tools
- [[Findings Lifecycle]]: confidence, status, triage, remediation
- [[Coverage and Statuses]]: how to read PASS, FAIL, BLOCKED and the coverage ratio
- [[Reports]]
- [[Network Testing]]: scope manifests and approvals
- [[Configuration]]
- [[CI Integration]]

## Reference

- [[Control Catalog]]: every control, domain A to R
- [[Cross-Domain Edges]]: AB1, CG1, FG1 and the rest
- [[Optional Scanners]]: gitleaks, semgrep, osv-scanner, trivy
- [[Architecture]]
- [[Writing a Check]]
- [[FAQ]]

PenSec is alpha software. It is not a certification, attestation or independently signed penetration test.
