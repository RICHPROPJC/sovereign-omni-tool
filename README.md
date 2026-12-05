# Sovereign Omni-Tool (`sov`)

[![CI](https://github.com/RICHPROPJC/sovereign-omni-tool/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/RICHPROPJC/sovereign-omni-tool/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Rust CLI dispatcher that finds Python tool scripts and runs them. Optional MCP
wrappers expose discovered tools to MCP-compatible clients.

This repository is the dispatcher and helpers used with Chau’s sov / sov-cli
workflow. It does **not** ship a full in-tree library of Python tools — put
scripts under `tools/` (or point `SOV_TOOLS_PATH` at them).

## What you get

| Piece | Role |
|-------|------|
| `sov` (Rust) | CLI: discover tools, run them, optional MCP over STDIO, `limit-rate` |
| `sov_mcp.py` | FastMCP wrapper that calls `sov` |
| `arsenal_dump.json` | Optional name → description map for MCP / docs |
| `categorize_arsenal.py` | Regenerates `arsenal_dump.json` from `sov <tool> --help` |
| `tools/` | Default place for `*.py` tool scripts (empty until you add some) |

## Requirements

- Rust (edition 2024 / current stable is fine)
- Python 3.10+
- For `sov_mcp.py`: `pip install mcp`

## Build

```bash
git clone https://github.com/RICHPROPJC/sovereign-omni-tool.git
cd sovereign-omni-tool
cargo build --release
```

Binary: `target/release/sov`. Put it on your `PATH`, or run it by path.

```bash
# optional
sudo cp target/release/sov /usr/local/bin/
# or
ln -s "$(pwd)/target/release/sov" ~/.local/bin/sov
```

## Usage

```
sov list                 # discovered tools
sov list --json          # same, as JSON
sov <tool> [args...]     # run tools/<tool>.py (or first match on the search path)
sov mcp                  # built-in MCP server over STDIO
sov limit-rate --rate N  # forward stdin lines at most N lines/second
sov --help
sov --version
```

Examples once tools exist:

```bash
sov list
sov my_tool --help
sov my_tool arg1 arg2
```

## Tool discovery

`sov` looks for `*.py` files in this order:

1. `$SOV_TOOLS_PATH` (path list: `:` on Unix, `;` on Windows)
2. `<binary-dir>/tools/`
3. `<binary-dir>/../tools/`
4. `<binary-dir>/../share/sov/tools/`
5. `~/.local/share/sov/tools/` (Unix) or `%APPDATA%\sov\tools\` (Windows)

Ignored: names starting with `test_`, and `__init__`.

```bash
export SOV_TOOLS_PATH="/opt/my-tools:$HOME/extra-tools"
sov list
```

See [`tools/README.md`](tools/README.md) for the expected script shape.

## MCP

**Option A — Rust STDIO server**

```bash
sov mcp
```

**Option B — FastMCP wrapper**

```bash
pip install mcp
python3 sov_mcp.py
```

| Variable | Meaning |
|----------|---------|
| `SOV_BIN` | Path to `sov` (else `$PATH`, then local `target/*/sov`) |
| `SOV_DUMP_PATH` | Path to `arsenal_dump.json` (else next to `sov_mcp.py`) |
| `SOV_TOOLS_PATH` | Extra directories for tool scripts |

Claude Desktop-style config sketch:

```json
{
  "mcpServers": {
    "sovereign-omni-tool": {
      "command": "python3",
      "args": ["/path/to/sovereign-omni-tool/sov_mcp.py"]
    }
  }
}
```

## Adding a tool

1. Add `tools/<name>.py` (or another directory on `SOV_TOOLS_PATH`).
2. Check `sov list` and `sov <name> --help`.
3. Optionally refresh descriptions: `cargo build && python3 categorize_arsenal.py`

## Development

```bash
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt
pip install ruff
ruff check sov_mcp.py categorize_arsenal.py
```

## Contributing

Short notes in [CONTRIBUTING.md](CONTRIBUTING.md). Issues and PRs are fine;
keep changes focused.

## License

[MIT](LICENSE) © RICHPROPJC
