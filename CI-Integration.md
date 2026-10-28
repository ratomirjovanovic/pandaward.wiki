# CI integration

## GitHub Action

From v0.1.3 the repository is a GitHub Action. Pin it, like every third-party action, to a full commit SHA.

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
      - id: pensec
        uses: ratomirjovanovic/pensec@<sha> # v0.1.6
        with:
          fail-on: high        # empty to never fail on findings
          new-only: "true"     # gate only on findings the pull request introduces
      - if: always()
        uses: github/codeql-action/upload-sarif@<sha> # v3
        with:
          sarif_file: ${{ steps.pensec.outputs.sarif-file }}
```

The action downloads the release binary for the runner (Linux and macOS on amd64 and arm64, Windows on amd64), refuses it if it does not match `SHA256SUMS`, runs `pensec init` when needed and a passive scan, and writes SARIF, HTML, Markdown and JSON reports to `pensec-report/`.

| Input | Default | Meaning |
|---|---|---|
| `version` | the action's release | PenSec release to download, without the leading `v` |
| `working-directory` | `.` | project to scan |
| `fail-on` | `high` | fail on open, non-hypothesis findings at or above this severity; empty never fails on findings |
| `new-only` | `false` | with a base ref, gate and summarize only findings that are not present at the base |
| `base-ref` | pull request base | commit or ref to compare against when `new-only` is true |
| `output-dir` | `pensec-report` | report directory, relative to the workspace |
| `summary` | `counts` | job summary: `counts`, `full` (lists findings with file and line) or `none` |

With `new-only`, the base commit is scanned in a separate git worktree with hooks disabled, and only findings whose fingerprints are new count. Job summaries of public repositories are public, so `summary: full` shows file names and lines to everyone. All inputs and outputs are in [`action.yml`](https://github.com/ratomirjovanovic/pensec/blob/main/action.yml).

## Without the action

The same in plain steps, for GitHub Actions or any other CI. Pin third-party actions to a full commit SHA.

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
          v=v0.1.6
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

Pin the version and check the checksum, as above, so a CI run never picks up an unreviewed binary. `go install github.com/ratomirjovanovic/pensec/cmd/pensec@v0.1.6` with `actions/setup-go` works as well.

`--fail-on` counts only open findings that are not hypotheses. Exit code 4 means the gate was reached; 1 means an error.

Do not upload the HTML report as a public artifact in public repositories; it describes weaknesses.

## Before each commit

With [pre-commit](https://pre-commit.com), add this to `.pre-commit-config.yaml` and run `pensec init` once in the project:

```yaml
repos:
  - repo: https://github.com/ratomirjovanovic/pensec
    rev: v0.1.6
    hooks:
      - id: pensec-system   # uses the pensec on your PATH
```

| Hook | Needs |
|---|---|
| `pensec-system` | `pensec` on your `PATH` (plugin, package or release binary) |
| `pensec` | Go 1.23 or later; pre-commit builds PenSec from the pinned `rev` |

Both run `pensec scan --quiet --fail-on high` once per commit and block it when open high or critical findings exist. The scan reads the working tree, not only the staged files.
