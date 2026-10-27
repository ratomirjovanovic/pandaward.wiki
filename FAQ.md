# FAQ

**Does PenSec prove my application is secure?**
No. It reports what it decided, with evidence, and lists what it did not decide.

**Why is coverage so low?**
Many important controls (authorization, business logic, session handling) cannot be decided from source alone. PenSec reports them as `BLOCKED` or `UNSUPPORTED` instead of pretending. Use `/pensec:review` for manual-assisted review.

**Does it send my code anywhere?**
No. The CLI makes no network requests in the passive profile. If you use the Claude Code plugin, Claude reads what the skills and tools return, which is redacted.

**Can Claude run network tests on its own?**
No. Approval requires an interactive terminal, the PreToolUse hook asks you before `pensec test`, and the `/pensec:test` skill can only be started by you.

**Why are some findings in test files low severity or missing?**
Code heuristics skip test, fixture and example paths and say so in the run detail. Secret checks still scan them at low severity, because test credentials are sometimes real.

**Is it open source?**
Yes, AGPL-3.0-only. Commercial licensing is available for uses that cannot meet the AGPL terms.

**Which platforms?**
Linux, macOS and Windows; CI runs on all three.
