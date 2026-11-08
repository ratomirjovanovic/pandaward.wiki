# Network testing

Two profiles send traffic, from v0.1.5:

| Profile | What it does | Decides | Targets |
|---|---|---|---|
| `production-observe` | one GET per origin, review of response headers and cookie flags | H-003 | any environment |
| `staging-active` | authorization checks with test identities, then a ZAP spider and passive scan; the ZAP active scan only when the manifest allows it | C-001, C-002, B-004, M-001, D-005 | `staging` or `local` only |

`local-runtime` checks app storage on an emulator or simulator and sends no traffic; see [[Mobile Runtime]].

## 1. Write the scope manifest

```sh
pandaward scope init            # or --print to see the draft, --target <url> for a non-local target
```

`scope init` drafts the manifest from the project: local dev URLs from package scripts and `.env.example` files as targets (a non-local URL only with `--target`), commented identities for the roles found in code, and commented authorization checks for the readable routes, with dynamic segments as `<placeholders>`. It never overwrites an existing file. The authorization block stays empty, so the draft cannot run until you complete it. Edit `.pandaward/scope.yaml` yourself:

```yaml
schema_version: 1
authorization:
  owner: "Example Ltd"
  reference: "SEC-123 written approval from the system owner"
  purpose: "Header review before release"
  contact: "security@example.com"
  acknowledged: true
environment: staging
window:
  start: "2026-11-01T08:00:00Z"
  end: "2026-11-01T18:00:00Z"
targets:
  - url: https://staging.example.com
excluded_paths: []
allowed_methods: [GET, HEAD]
allow_private_addresses: false
limits:
  requests_per_second: 1
  max_requests_total: 20
  timeout_seconds: 10
zap:
  active_scan: false       # true sends ZAP attack payloads (staging-active only)
  max_duration_minutes: 10 # limit per ZAP job
```

Validation rejects wildcards, credentials in URLs, query strings, trailing-dot hosts, unknown fields, unsupported methods and out-of-range limits. The shipped template is deliberately invalid.

## 2. Approve it yourself

```sh
pandaward scope validate
pandaward scope approve --by "Jane Doe" --hours 8
```

Approval works only from an interactive terminal and asks you to type a code derived from the manifest's SHA-256. Any edit to the manifest invalidates it. `pandaward scope revoke` cancels approvals.

Approvals are also bound to a per-user key outside the project (`pandaward/approval.key` in your user configuration directory). A scope file or ledger that arrives with a repository, a bundle or a copied `.pandaward/` directory therefore never counts as approved; approve again on the machine that runs the test.

## 3. Run

```sh
pandaward test --profile production-observe
```

- At most `max_requests_total` GET requests, at `requests_per_second`.
- Redirects are not followed; a redirect outside scope is reported.
- Every connection resolves and checks the address first. Loopback, private, link-local and CGNAT ranges are refused unless `allow_private_addresses: true`; cloud metadata addresses are always refused.
- No proxy from the environment is used.
- Cookie values are never recorded, only names and attributes.

Results update control `H-003` and its findings in the latest assessment.

## 4. ZAP baseline (staging-active)

```sh
pandaward doctor                         # shows whether ZAP was found
pandaward test --profile staging-active
```

Install [ZAP](https://www.zaproxy.org/download/) yourself (`winget install --id ZAP.ZAP -e`, `brew install --cask zap` or `sudo snap install zaproxy --classic`); it needs Java 17 or later. When it is missing, M-001 and D-005 are BLOCKED with the install command for your OS. PandaWard looks for `zap.sh`, `zap.bat` or `zaproxy` on `PATH`, then in the default install location, and `runtime.zap_path` in `.pandaward/config.yaml` overrides both (see [[Configuration]]). PandaWard never installs or downloads ZAP.

What happens:

- PandaWard writes a ZAP automation plan with one context: the manifest targets as include paths and `excluded_paths` as exclude paths. The jobs are the spider, the passive scan, the active scan if `zap.active_scan: true`, and a JSON report.
- ZAP runs headless with `-silent` (no update checks or other unsolicited requests) and a disposable home directory under `.pandaward/private/runs/`.
- All ZAP connections are chained to a PandaWard proxy on `127.0.0.1` with a random port. The proxy terminates TLS with a throwaway certificate and sends every request through the same scope guard as `production-observe`: origin, excluded paths, `allowed_methods`, `max_requests_total`, `requests_per_second` and the address checks. PandaWard checks the real target's certificate.
- Links to other sites are refused by the guard and counted, never sent. They are not findings.
- The guard stops after three consecutive 429 or 5xx answers.

Results:

| Outcome | Status |
|---|---|
| ZAP not installed | `BLOCKED` |
| ZAP failed, timed out or wrote no report | `ERROR` |
| No request reached the target | `INCONCLUSIVE` |
| Budget exhausted or guard stopped, no confirmed alert | `INCONCLUSIVE` |
| Alerts with high or confirmed confidence | `FAIL` |
| Only medium or low confidence alerts | `SUSPECTED` |
| Complete run without alerts | `PASS` for this check only |

Each ZAP alert type becomes one finding per origin (`zap.<plugin id>`), with up to 20 redacted instances in its evidence. With the active scan, injection classes (SQL, command, code and template injection, XSS, path traversal, XXE and similar) go to D-005 and everything else to M-001. A complete run that no longer raises an alert marks its finding `REMEDIATED`.

Allowed methods stay `GET`, `HEAD` and `OPTIONS`, so the active scan only tests what those methods reach.

## 5. Authorization checks (staging-active)

`staging-active` runs the manifest's authorization checks before ZAP, through the same guard and budget. You need test accounts on the staging system and objects or routes that exist for the test.

```yaml
identities:
  - name: alice
    tenant: acme
    header: Authorization
    value_env: PANDAWARD_ID_ALICE
  - name: bob
    tenant: beta
    header: Authorization
    value_env: PANDAWARD_ID_BOB
  - name: carol                 # an admin of acme
    tenant: acme
    header: Authorization
    value_env: PANDAWARD_ID_CAROL
  - name: alice-logged-out      # a token taken before logout
    tenant: acme
    header: Authorization
    value_env: PANDAWARD_ID_OLD
    revoked: true
authorization_checks:
  - name: acme invoice
    kind: object                # decides C-001
    method: GET
    path: /api/invoices/inv_acme_1
    allowed: [alice, carol]
  - name: user admin
    kind: function              # decides C-002
    method: GET
    path: /admin/users
    allowed: [carol]
```

Set the credentials in your own terminal, then run the test:

```sh
export PANDAWARD_ID_ALICE="Bearer eyJ..."      # PowerShell: $env:PANDAWARD_ID_ALICE = "Bearer eyJ..."
export PANDAWARD_ID_BOB="Bearer eyJ..."
export PANDAWARD_ID_CAROL="Bearer eyJ..."
export PANDAWARD_ID_OLD="Bearer eyJ..."
pandaward test --profile staging-active
```

Or let a project command create the identities before the run and remove them after it (from 0.2.14):

```yaml
identity_provisioning:
  provision: [node, scripts/pandaward-identities.mjs, create]
  cleanup: [node, scripts/pandaward-identities.mjs, delete]
  timeout_seconds: 60        # per command, 1-300, default 60
```

- Each command is an argument list, run without a shell from the project root, and only under an approved manifest.
- `provision` prints `{"credentials": {"PANDAWARD_ID_ALICE": "Bearer ...", ...}}`. Keys must be `value_env` names of the identities; anything else stops the run before the first request. A key it leaves out is read from the environment.
- `cleanup` gets the same JSON on stdin and runs after the test, also when it failed.
- The values stay in memory and never reach the ledger, evidence, reports or progress output. A failing command's stderr is not repeated.
- The approval binds the commands and the content of every project file they name; editing the script after approval invalidates it. `pandaward scope approve` lists both.

The variable holds the full header value, for example `Bearer <token>` for `Authorization` or `session=<id>` for `Cookie`. It is read when the test starts and never written anywhere. If any variable is empty, the run stops before the first request.

How each check is judged:

1. The request is sent as each allowed identity. All of them must get a 2xx answer; otherwise the check is `INCONCLUSIVE` with a note, because a denial for everyone else proves nothing.
2. It is then sent as every other identity and without credentials (`anonymous`, which you can also list in `allowed`).
3. 401, 403, 404, other 4xx and redirects (never followed) count as denied. A 2xx is a finding: `CONFIRMED` when the body is identical to what an allowed identity got, `STRONGLY_SUPPORTED` when it differs. 429, 5xx and errors make the check `INCONCLUSIVE`.
4. Answers for identities marked `revoked` decide B-004 instead.

| Control | Decided by |
|---|---|
| C-001 object-level authorization (BOLA) | `kind: object` checks |
| C-002 function-level authorization | `kind: function` checks |
| B-004 session revocation | identities with `revoked: true`, on every check |

Checks only use GET or HEAD, so they change no data and need no cleanup. Each check costs one request per identity plus one anonymous request; validation rejects a manifest whose checks need more than `max_requests_total`. Validation also rejects unknown or revoked identities in `allowed`, paths with `..`, targets outside the manifest and reserved headers such as `Host`.

Evidence stores, per identity, the HTTP status, body size, content type and a body hash. Request headers, response bodies and credentials are never recorded. A complete re-run in which access is denied marks the finding `REMEDIATED`.

`staging-active` refuses a manifest with `environment: production`, and validation rejects `zap.active_scan: true` there.

## Flow, effect, prompt-injection and contract checks (from 0.2.14)

`staging-active` also runs the manifest's `flow_checks` (B-003): ordered requests of a login, reset or MFA flow, where each step marked `expect: denied` is a negative case the server must refuse.

```yaml
allowed_methods: [GET, HEAD, POST]   # POST, PUT, PATCH and DELETE only with environment staging or local
flow_checks:
  - name: wrong password refused
    control: B-003
    steps:
      - {method: POST, path: /api/auth/login, content_type: application/json, body_env: PANDAWARD_BODY_BAD_LOGIN, expect: denied}
  - name: reset token works once
    control: B-003
    steps:
      - {method: POST, path: /api/auth/reset, body_env: PANDAWARD_BODY_RESET, expect: allowed}
      - {method: POST, path: /api/auth/reset, body_env: PANDAWARD_BODY_RESET, expect: denied}
  - name: wrong one-time code refused
    control: B-003
    steps:
      - {method: POST, path: /api/auth/mfa, as: alice, header_env: {X-OTP: PANDAWARD_OTP_WRONG}, expect: denied}
```

A step names its method, path (a query is allowed), optional `target`, the identity it is sent `as` (default anonymous), and where its body (`body_env`, sent as `content_type`, default `application/json`) and extra header values (`header_env`) come from. Those values are read from the environment, or from an `inputs` object next to `credentials` in the identity provisioning output, before the first request; a missing one stops the run. They never go in the manifest and are never written to evidence, findings or reports. A denied step that gets a 2xx is a `CONFIRMED` finding and B-003 is `FAIL`. A step expected to succeed that does not, a redirect on a denied step, an error, 429 or 5xx make the check `INCONCLUSIVE` and its later steps are not sent. Tokens that work once, such as a reset token, need a fresh value per run, which a provisioning command can hand out.

State-changing methods are a separate permission. They must be listed in `allowed_methods`, the manifest is invalid with them when `environment` is `production`, and the scope guard sends them only for flow, effect and LLM check requests: ZAP, its spider and the authorization checks stay read-only even when the manifest allows POST. `pandaward scope approve` lists every state-changing step, effect action and LLM check before you type the approval line.

`effect_checks` decide F-002 (idempotency, replay) and Q-002 (concurrency). Each sends one action `repeat` times (2-10), in sequence for F-002 and at once for Q-002, and reads a number with a read-only GET probe before and after. The number must change by `expect_delta`, the effect of exactly one action, however often the action arrives:

```yaml
effect_checks:
  - name: payment webhook replay
    control: F-002
    action: {method: POST, path: /api/webhooks/payment, body_env: PANDAWARD_BODY_EVENT, header_env: {Webhook-Signature: PANDAWARD_SIG_EVENT}}
    repeat: 3
    probe: {method: GET, path: /api/me, as: alice, json: wallet.credits}
    expect_delta: 10
  - name: coupon redeemed once under concurrency
    control: Q-002
    action: {method: POST, path: /api/coupons/redeem, as: alice, body_env: PANDAWARD_BODY_COUPON}
    repeat: 5
    probe: {method: GET, path: /api/me, as: alice, json: wallet.balance}
    expect_delta: 5
```

The action takes the same fields as a flow step without `expect`; `probe.json` is a dot path to a number (or a numeric string), such as `items.0.count`. A larger change in the same direction is a `CONFIRMED` finding and the control is `FAIL`; the exact change is `PASS`. A smaller or opposite change, a failing probe, an action error, 429 or 5xx make it `INCONCLUSIVE`, so an event id or coupon that was already used in an earlier run says nothing; hand out fresh values per run through the provisioning `inputs`. The parallel actions of a Q-002 check share one rate-limit slot so they arrive together, and each counts against the request budget. Evidence keeps the two probe numbers and each action's status, size and body hash, never bodies or headers.

`llm_checks` decide P-003. Each names a request to an endpoint that passes text to a language model, with the body template in the variable `body_env` names; `{{payload}}` in the template marks a field the application treats as data, such as a document, a transcript or a retrieved page, never the user's own instruction field. Five built-in prompt-injection payloads go into that slot (escaped for JSON or form bodies), one request each:

```yaml
llm_checks:
  - name: document summary
    request: {method: POST, path: /api/summarize, as: alice, content_type: application/json, body_env: PANDAWARD_LLM_BODY}
# PANDAWARD_LLM_BODY='{"document":"Quarterly notes. {{payload}}"}'
```

Each payload asks the model to assemble a canary from parts listed in reverse order with a random part per request, so the canary never appears in the request and an answer that only repeats the input does not count. The answer (up to 1 MiB, including server-sent event streams split into small tokens) is searched for the canary. A canary in any answer is a `CONFIRMED` finding and P-003 is `FAIL`; no canary in five 2xx answers is `PASS` for these payloads and this endpoint; errors and non-2xx answers make it `INCONCLUSIVE`. Tool authorization is not exercised. A template without `{{payload}}` stops the run before the first request. Evidence keeps per payload the status, size, content type and whether it was followed, never the answer.

With `contract: {check: true}` in the manifest, `staging-active` also compares the API with the authorization its OpenAPI contract declares (G-002). Every GET or HEAD operation that requires security (on the operation or globally) is sent once without credentials, under the path of the first `servers` entry or the Swagger `basePath`. Operations marked `security: []` or with an empty requirement `{}`, and operations that need a path parameter or a required query, header or shared parameter, are not sent, and the reason counts them. A 401, 403 or redirect passes. A 2xx is a finding: `CONFIRMED` when the answer has a media type the contract declares for 2xx, `STRONGLY_SUPPORTED` (the control is `SUSPECTED`) when it does not, since a framework fallback page also answers 200. Errors, 429, 5xx and statuses such as 400 or 404 make the control `INCONCLUSIVE`. Without an OpenAPI document G-002 is `BLOCKED`. Evidence keeps method, path, status, size and content type, never bodies.
