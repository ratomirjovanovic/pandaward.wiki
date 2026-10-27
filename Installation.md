# Installation

## Requirements

- Go 1.23 or later to build from source
- git (optional, used read-only to list tracked files and HEAD)
- Claude Code, if you want the plugin

## Build the CLI

```sh
git clone https://github.com/ratomirjovanovic/pensec
cd pensec
go build -o bin/pensec ./cmd/pensec          # Linux and macOS
go build -o bin/pensec.exe ./cmd/pensec      # Windows
```

Put `bin/` on your PATH, or call the binary by path. Check the build:

```sh
pensec version
pensec doctor
```

You can also install with `go install github.com/ratomirjovanovic/pensec/cmd/pensec@latest`.

## Install the Claude Code plugin

From the marketplace in this repository:

```text
/plugin marketplace add ratomirjovanovic/pensec
/plugin install pensec@pensec
```

Or load a local checkout for development:

```sh
claude --plugin-dir /path/to/pensec
```

The plugin's hooks and MCP server run `bin/pensec` inside the plugin directory, and Claude Code puts that directory on the Bash tool's PATH. Until prebuilt binaries ship ([issue #4](https://github.com/ratomirjovanovic/pensec/issues/4)), build the binary into the plugin's `bin/` directory as shown above. If the binary is missing, the hooks fail without blocking Claude Code, and the `/pensec:*` skills report the error.

Validate a checkout with `claude plugin validate .`.

## Optional scanners

PenSec never installs or downloads tools. See [[Optional Scanners]] for what each adds and its network needs.
