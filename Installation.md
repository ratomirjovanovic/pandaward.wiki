# Installation

PenSec is one self-contained binary. Pick the way that fits you:

| You want | Use |
|---|---|
| PenSec inside Claude Code (skills, agents, hooks, MCP) | [Claude Code plugin](#claude-code-plugin) |
| A command-line tool | [Homebrew or Scoop](#package-managers), a [prebuilt binary](#prebuilt-binary) or [go install](#go-install) |
| PenSec in CI or before each commit | [[CI Integration]] |
| To change PenSec itself | [Build from source](#build-from-source) |

The current version is **0.1.3**. All releases are on the [releases page](https://github.com/ratomirjovanovic/pensec/releases).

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

### Updating the plugin

```text
/plugin marketplace update pensec
```

Then restart Claude Code. `/plugin` shows the installed version.

### Removing the plugin

```text
/plugin uninstall pensec-windows@pensec        # or pensec@pensec
/plugin marketplace remove pensec
```

Your projects keep their `.pensec/` directories; delete them yourself if you no longer need the results.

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

Update with `brew upgrade pensec` or `scoop update pensec`.

## Prebuilt binary

Each release has binaries for Linux and macOS (amd64 and arm64) and Windows (amd64), plus `SHA256SUMS`. Release links name the version, because 0.x releases are marked as prereleases and `releases/latest` does not point to them.

### Linux and macOS

```sh
v=v0.1.3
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
$v = "v0.1.3"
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

## Optional scanners

PenSec works without any other tool. If gitleaks, semgrep, osv-scanner or trivy are installed, it uses them for extra controls. It never installs or downloads them. `pensec doctor` shows what it found; see [[Optional Scanners]].

## Requirements

- No runtime dependencies. git is optional and only used read-only to list tracked files and the current commit.
- Claude Code for the plugin.
- Go 1.23 or later only for `go install` or source builds.
