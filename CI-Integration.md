# CI integration

GitHub Actions example. Pin third-party actions to a full commit SHA.

```yaml
name: pensec
on: [pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha> # v4
        with:
          persist-credentials: false
      - name: Install PenSec
        run: |
          v=v0.1.2
          curl -fsSLO https://github.com/ratomirjovanovic/pensec/releases/download/$v/pensec-linux-amd64
          curl -fsSLO https://github.com/ratomirjovanovic/pensec/releases/download/$v/SHA256SUMS
          sha256sum --ignore-missing -c SHA256SUMS
          install -m 0755 pensec-linux-amd64 /usr/local/bin/pensec
      - run: pensec init
      - run: pensec scan --fail-on high
      - if: always()
        run: pensec report --format sarif,html --out pensec-report
      - if: always()
        uses: github/codeql-action/upload-sarif@<sha> # v3
        with:
          sarif_file: pensec-report
```

Pin the version and check the checksum, as above, so a CI run never picks up an unreviewed binary. `go install github.com/ratomirjovanovic/pensec/cmd/pensec@v0.1.2` with `actions/setup-go` works as well.

`--fail-on` counts only open findings that are not hypotheses. Exit code 4 means the gate was reached; 1 means an error.

Do not upload the HTML report as a public artifact in public repositories; it describes weaknesses.
