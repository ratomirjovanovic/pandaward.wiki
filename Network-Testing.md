# Network testing

Only one profile sends traffic today: `production-observe`, a passive review of response headers and cookie flags. `staging-active` and `local-runtime` are on the roadmap and report `UNSUPPORTED`.

## 1. Write the scope manifest

```sh
pensec scope init
```

Edit `.pensec/scope.yaml` yourself:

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
```

Validation rejects wildcards, credentials in URLs, query strings, trailing-dot hosts, unknown fields, unsupported methods and out-of-range limits. The shipped template is deliberately invalid.

## 2. Approve it yourself

```sh
pensec scope validate
pensec scope approve --by "Jane Doe" --hours 8
```

Approval works only from an interactive terminal and asks you to type a code derived from the manifest's SHA-256. Any edit to the manifest invalidates it. `pensec scope revoke` cancels approvals.

Approvals are also bound to a per-user key outside the project (`pensec/approval.key` in your user configuration directory). A scope file or ledger that arrives with a repository, a bundle or a copied `.pensec/` directory therefore never counts as approved; approve again on the machine that runs the test.

## 3. Run

```sh
pensec test --profile production-observe
```

- At most `max_requests_total` GET requests, at `requests_per_second`.
- Redirects are not followed; a redirect outside scope is reported.
- Every connection resolves and checks the address first. Loopback, private, link-local and CGNAT ranges are refused unless `allow_private_addresses: true`; cloud metadata addresses are always refused.
- No proxy from the environment is used.
- Cookie values are never recorded, only names and attributes.

Results update control `H-003` and its findings in the latest assessment.
