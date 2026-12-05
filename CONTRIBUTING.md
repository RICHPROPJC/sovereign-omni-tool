# Contributing

Thanks for looking at the project. This repo is a small Rust dispatcher plus
MCP helpers for personal / workflow use — keep PRs focused and honest about
what the code actually does.

## Setup

- Rust (stable) and Python 3.10+
- `cargo build` then `cargo test`
- Optional: `pip install mcp ruff`

```bash
git clone https://github.com/RICHPROPJC/sovereign-omni-tool.git
cd sovereign-omni-tool
cargo build
cargo test
```

## Layout

```
src/main.rs           — CLI, tool discovery, STDIO MCP, limit-rate
tools/                — Python tool scripts (add your own)
sov_mcp.py            — FastMCP wrapper
arsenal_dump.json     — optional tool descriptions
categorize_arsenal.py — regenerate arsenal_dump.json
.github/workflows/ci.yml
```

## Changes

1. Branch off `master`.
2. Prefer small PRs: one concern each.
3. Before opening a PR:

```bash
cargo fmt
cargo clippy -- -D warnings
cargo test
ruff check sov_mcp.py categorize_arsenal.py   # if Python changed
```

4. If you add a tool under `tools/`, document any non-stdlib deps in
   `tools/README.md`, and regenerate `arsenal_dump.json` when descriptions matter.

## Commit style

Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`)
are preferred but not required.

## Bugs

Include `sov --version`, OS/Python versions, the command you ran, and the full
error output.
