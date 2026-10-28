# Quick start

Install PenSec first ([[Installation]]). Then run these in the root of a project you own or are authorized to assess.

```sh
pensec init       # creates .pensec/ and prints what the inventory found
pensec plan       # which controls apply, which are automated, which need a human
pensec routes     # entrypoints PenSec discovered, with file and line
pensec scan       # passive scan
pensec findings   # open findings, confirmed first
pensec fix-plan   # ordered remediation
pensec report     # .pensec/reports/*.html, .md, .json, .sarif
```

`pensec assess` runs init, scan and reports in one step.

In Claude Code there is nothing to type beyond asking Claude to check the project's security, or `/pensec:start`. Claude runs the whole assessment, asks one question at the end and carries out what you choose, retesting after every fix and after later edits. See [Hands-free use](Claude-Code-Plugin#hands-free-use).

## Reading the scan output

```text
Assessment asmt_0001_20261027T114349Z: COMPLETE
Adapters:
  builtin-code       OK           1 signals  code heuristics
  builtin-cicd       OK           2 signals  1 workflows
  gitleaks           BLOCKED      0 signals  gitleaks is not installed (optional; run `pensec doctor`)
Controls: BLOCKED 8, FAIL 3, INCONCLUSIVE 1, NOT_APPLICABLE 24, PASS 15, SUSPECTED 1, UNSUPPORTED 4
Decisive coverage: 18/32 applicable controls (56%). Edges: 4 (0 verified, 1 failed, 3 open)
```

- `COMPLETE` means every enabled adapter finished; `INCOMPLETE` means one errored or the run timed out. An incomplete run is never a clean run.
- Decisive coverage counts `PASS` and `FAIL` over applicable controls. It is not the share of vulnerabilities found. See [[Coverage and Statuses]].
- `BLOCKED` controls need a tool, an approval or a human review.

## Fix and retest

```sh
# edit the code
pensec retest --changed   # re-run only what the changes affect
pensec diff               # what changed between the last two assessments
```

`retest` lists changed files, re-runs the scan and reports remediated, reopened and new findings. A finding becomes `REMEDIATED` only when the check that found it runs again successfully and no longer sees it. See [[Retest and Delta]].

## Files PenSec creates

| Path | Commit it? | Contents |
|---|---|---|
| `.pensec/config.yaml` | yes | settings |
| `.pensec/scope.yaml` | your choice | network test authorization |
| `.pensec/.gitignore` | yes | keeps private data out of git |
| `.pensec/private/` | no | SQLite ledger, redacted evidence, raw tool output |
| `.pensec/reports/` | no | rendered reports |
