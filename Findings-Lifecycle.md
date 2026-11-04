# Findings lifecycle

## Confidence

| Confidence | Meaning |
|---|---|
| `CONFIRMED` | A deterministic check observed the condition and recorded evidence. Exploitability is not implied. |
| `STRONGLY_SUPPORTED` | A specific signal with a low false-positive rate, or a hypothesis confirmed by a human. |
| `HYPOTHESIS` | Heuristic or model-proposed. Never listed as confirmed. |

## Status

```mermaid
stateDiagram-v2
    [*] --> OPEN: first observed
    OPEN --> REMEDIATED: collector ran OK and no longer observes it
    REMEDIATED --> REOPENED: observed again
    REOPENED --> REMEDIATED
    OPEN --> REMEDIATED: human, with note (findings no collector re-checks)
    OPEN --> FALSE_POSITIVE: human, with note
    OPEN --> RISK_ACCEPTED: human, with note and expiry
    RISK_ACCEPTED --> REOPENED: expiry passed and still observed
    FALSE_POSITIVE --> REOPENED: human reopen
```

- If the collector that found an issue did not run or failed, the finding stays open and is marked `STALE` instead of being closed.
- Editing a file marks its findings `STALE` until the next scan.
- Fingerprints use the rule, the file, a stable key and the normalized redacted line, not line numbers, so moving code within a file does not create duplicates.
- Identical hits of one rule in one file are told apart by position: they are matched to their findings in line order with the smallest total shift. Fixing one of them remediates that one, and lines added above them keep each finding on its own hit.
- When a file is moved or renamed, its findings follow it. A finding whose file is gone continues under the new path when the same collector reports the same rule, key and line there; it keeps its ID, status and triage, `pandaward events` records `moved from <old> to <new>`, and retest and `diff` report it as moved, not fixed. If the collector reports no line (semgrep without a login), the new file must have exactly the content the old one had, otherwise the old finding is remediated and a new one opened.

## Triage

```sh
pandaward findings show PW-0007
pandaward findings false-positive PW-0007 --by "Jane" --note "value is a compile-time constant"
pandaward findings accept-risk PW-0003 --by "Jane" --note "internal admin tool" --expires 2027-03-01
pandaward findings confirm PW-0012 --by "Jane" --note "reproduced with two test tenants"
pandaward findings remediated PW-0012 --by "Jane" --note "fixed in #42"
```

`remediated` (from 0.2.8) closes a finding that no collector re-checks, mostly the specialist reviewers' findings (`review.*`), once you have fixed it. A finding a rule reported closes by itself on the next scan; if you mark one remediated and the rule still sees it, it becomes `REOPENED`, and so does a reviewer finding when a review records the same issue again. Marking a hypothesis remediated also confirms it.

Every change records the reviewer and note and appends an audit event (`pandaward events`).

A signal you mark as a false positive stops counting toward its control on the next full scan (`pandaward retest`, not `--changed`), as long as the code on the flagged line is unchanged; the control reason names how many were dismissed and by whom, and a control left with none is PASS. Triage itself never changes a control. Signals without a code snippet (a missing lockfile, osv, trivy and similar) and risk-accepted findings still count (from 0.2.11).

A false positive you close, or a reviewer finding you confirm that no rule caught, can go back to the PandaWard project as a report so the rule gets fixed: `pandaward feedback pending` lists them and `pandaward feedback submit` sends them after asking ([[Claude Code Plugin]]).
