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
      - uses: actions/setup-go@<sha> # v5
        with:
          go-version: '1.23'
      - run: go install github.com/ratomirjovanovic/pensec/cmd/pensec@latest
      - run: pensec init
      - run: pensec scan --fail-on high
      - if: always()
        run: pensec report --format sarif,html --out pensec-report
      - if: always()
        uses: github/codeql-action/upload-sarif@<sha> # v3
        with:
          sarif_file: pensec-report
```

`--fail-on` counts only open findings that are not hypotheses. Exit code 4 means the gate was reached; 1 means an error.

Do not upload the HTML report as a public artifact in public repositories; it describes weaknesses.
