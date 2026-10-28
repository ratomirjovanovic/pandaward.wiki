# Installation

PenSec is one self-contained binary. Pick the way that fits you:

| You want | Use |
|---|---|
| PenSec inside Claude Code (skills, agents, hooks, MCP) | [Claude Code plugin](#claude-code-plugin) |
| A command-line tool | [Homebrew or Scoop](#package-managers), a [prebuilt binary](#prebuilt-binary) or [go install](#go-install) |
| PenSec in CI or before each commit | [[CI Integration]] |
| To change PenSec itself | [Build from source](#build-from-source) |

The current version is **0.1.6**. All releases are on the [releases page](https://github.com/ratomirjovanovic/pensec/releases).

## Claude Code plugin

The plugin ships prebuilt, checksum-verified binaries. You do not need Go or any other tool.

**1. Add the marketplace** (once per machine). In Claude Code, type:

```text
/plugin marketplace add ratomirjovanovic/pensec
```

**2. Install the plugin for your system:**

```text
/plugin install pensec@pensec              # macOS and Linux (amd64, arm64)
/plugin install pensec-windows@pensec      # Windows (amd64)
```

**3. Restart Claude Code** (`/exit`, then start `claude` again).

**4. Check it.** `/plugin` lists the plugin as enabled, and `/mcp` shows `plugin:pensec:pensec` as connected. Then open a project and ask Claude to check its security, or run `/pensec:start`.

The same steps work from a terminal:

```sh
claude plugin marketplace add ratomirjovanovic/pensec
claude plugin install pensec-windows@pensec    # or pensec@pensec on macOS and Linux
```

Install only one of the two plugins. Both are called `pensec` inside Claude Code, and the macOS and Linux plugin cannot start on Windows.

### Updating the plugin

Claude Code updates third-party marketplaces only when you turn that on. Pick one:

- **Automatic (recommended).** Run `/plugin`, open **Marketplaces**, select `pensec` and choose **Enable auto-update**. Claude Code then refreshes the marketplace and updates the plugin when it starts.
- **By hand**, whenever a new version is out:

  ```text
  /plugin marketplace update pensec
  ```

  and from a terminal, to update the installed plugin to the version the marketplace now lists:

  ```sh
  claude plugin update pensec-windows@pensec    # or pensec@pensec on macOS and Linux
  ```

Restart Claude Code after updating (`/exit`, then `claude`). `/plugin` shows the installed version and `/mcp` should list `plugin:pensec:pensec` as connected. Existing `.pensec/` ledgers are migrated automatically on first use.

If `/plugin` still shows an old version after that, reinstall:

```text
/plugin uninstall pensec-windows@pensec
/plugin install pensec-windows@pensec
```

### Removing the plugin

```text
/plugin uninstall pensec-windows@pensec        # or pensec@pensec
/plugin marketplace remove pensec
```

Then restart Claude Code. This removes the skills, agents, hooks, MCP server and the binaries that came with the plugin. Project results stay; see [Uninstalling](#uninstalling) for those.

If any step fails, see [[Troubleshooting]].

## Package managers

The PenSec repository is also a Homebrew tap and a Scoop bucket. Both check the download against the SHA-256 in the manifest.

```sh
# macOS and Linux
brew tap ratomirjovanovic/pensec https://github.com/ratomirjovanovic/pensec
brew install ratomirjovanovic/pensec/pensec
```

```powershell
# Windows
scoop bucket add pensec https://github.com/ratomirjovanovic/pensec
scoop install pensec/pensec
```

Update with `brew upgrade pensec` or `scoop update pensec`. Once the winget package is published, `winget install RatomirJovanovic.PenSec` and `winget upgrade RatomirJovanovic.PenSec` work as well.

## Prebuilt binary

Each release has binaries for Linux and macOS (amd64 and arm64) and Windows (amd64), plus `SHA256SUMS`. Release links name the version, because 0.x releases are marked as prereleases and `releases/latest` does not point to them.

### Linux and macOS

```sh
v=v0.1.6
os=linux        # or darwin
arch=amd64      # or arm64
curl -fLO https://github.com/ratomirjovanovic/pensec/releases/download/$v/pensec-$os-$arch
curl -fLO https://github.com/ratomirjovanovic/pensec/releases/download/$v/SHA256SUMS
grep " pensec-$os-$arch\$" SHA256SUMS | sha256sum -c    # macOS: ... | shasum -a 256 -c; must print OK
chmod +x pensec-$os-$arch
sudo mv pensec-$os-$arch /usr/local/bin/pensec
pensec version
```

### Windows (PowerShell)

```powershell
$v = "v0.1.6"
Invoke-WebRequest https://github.com/ratomirjovanovic/pensec/releases/download/$v/pensec-windows-amd64.exe -OutFile pensec.exe
Invoke-WebRequest https://github.com/ratomirjovanovic/pensec/releases/download/$v/SHA256SUMS -OutFile SHA256SUMS
(Get-FileHash pensec.exe).Hash.ToLower()
Select-String pensec-windows-amd64.exe SHA256SUMS   # the two hashes must match
.\pensec.exe version
```

Move `pensec.exe` to a folder on your `PATH` so you can run `pensec` from any project.

Checksums, signed build provenance and the SBOM can be verified as described in [[Verifying Releases]].

## go install

With Go 1.23 or later:

```sh
go install github.com/ratomirjovanovic/pensec/cmd/pensec@latest
pensec version
```

The binary lands in `$(go env GOPATH)/bin`; make sure that directory is on your `PATH`.

## Build from source

```sh
git clone https://github.com/ratomirjovanovic/pensec
cd pensec
go build -o bin/pensec ./cmd/pensec          # Linux and macOS
go build -o bin/pensec.exe ./cmd/pensec      # Windows
go test ./...
```

To load a checkout as a plugin while developing, build the binary into `bin/` as above and run `claude --plugin-dir /path/to/pensec`. Validate plugin changes with `claude plugin validate .`.

## Updating

| Installed with | Update |
|---|---|
| Claude Code plugin | auto-update, or `/plugin marketplace update pensec` plus `claude plugin update`, see [above](#updating-the-plugin) |
| Homebrew | `brew update && brew upgrade pensec` |
| Scoop | `scoop update; scoop update pensec` |
| winget | `winget upgrade RatomirJovanovic.PenSec` |
| Release binary | download the new binary and `SHA256SUMS`, check them as above, replace the old file |
| go install | run the same `go install ...@latest` again |
| Source | `git pull`, then build again |

`pensec version` shows the installed version. The plugin and a separately installed CLI are independent: updating one does not update the other, and inside Claude Code the plugin's own binary is the one that runs.

## Uninstalling

### 1. Remove PenSec itself

| Installed with | Remove |
|---|---|
| Claude Code plugin | `/plugin uninstall pensec-windows@pensec` (or `pensec@pensec`), then `/plugin marketplace remove pensec`, then restart Claude Code |
| Homebrew | `brew uninstall pensec`, then `brew untap ratomirjovanovic/pensec` |
| Scoop | `scoop uninstall pensec`, then `scoop bucket rm pensec` |
| winget | `winget uninstall RatomirJovanovic.PenSec` |
| Release binary | delete `pensec` (for example `/usr/local/bin/pensec`) or `pensec.exe` from the folder on your `PATH` |
| go install | delete `pensec` from `$(go env GOPATH)/bin` |
| Source | delete the checkout |

### 2. Remove project data (optional)

PenSec keeps everything for a project in `.pensec/` at the project root:

| Path | Contents | Committed? |
|---|---|---|
| `.pensec/config.yaml` | project settings | may be committed |
| `.pensec/scope.yaml` | scope manifest for network tests | may be committed |
| `.pensec/private/` | ledger (`state.db`), evidence, raw tool output, disposable tool homes | never (gitignored) |
| `.pensec/reports/` | HTML, Markdown, JSON, SARIF and CSV reports | never (gitignored) |

Delete the directory to remove all results for that project:

```sh
rm -rf .pensec                         # macOS and Linux
```

```powershell
Remove-Item -Recurse -Force .pensec    # Windows
```

If `config.yaml` or `scope.yaml` were committed, remove them from the repository with `git rm -r .pensec` instead. Keep a copy of the reports first if you still need them.

### 3. Remove the approval key (optional)

Scope approvals are bound to a per-user key outside every project. Deleting it invalidates every approval on this machine:

| System | Path |
|---|---|
| Windows | `%AppData%\pensec\approval.key` |
| macOS | `~/Library/Application Support/pensec/approval.key` |
| Linux | `$XDG_CONFIG_HOME/pensec/approval.key`, usually `~/.config/pensec/approval.key` |

Delete the `pensec` folder at that location. If you set `PENSEC_CONFIG_DIR`, the key is in that directory instead.

### 4. Remove integrations you added (optional)

- **pre-commit:** delete the `ratomirjovanovic/pensec` entry from `.pre-commit-config.yaml`; `pre-commit clean` removes the cached hook repository.
- **GitHub Actions:** delete the `ratomirjovanovic/pensec` step from your workflows. Results already uploaded as SARIF stay in code scanning until you dismiss or delete them there.
- **Optional scanners:** PenSec never installs them, so they stay installed. Remove them with the package manager you used if you no longer need them.

PenSec writes nothing else: no services, no scheduled tasks, no registry entries, no telemetry and no files outside the locations above.

## Optional scanners

PenSec works without any other tool. If gitleaks, semgrep, osv-scanner or trivy are installed, it uses them for extra controls. It never installs or downloads them. `pensec doctor` shows what it found; see [[Optional Scanners]].

## Requirements

- No runtime dependencies. git is optional and only used read-only to list tracked files and the current commit.
- Claude Code for the plugin.
- Go 1.23 or later only for `go install` or source builds.
