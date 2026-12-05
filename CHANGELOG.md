# Changelog

Notable changes to this project. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Removed

- AI/open-source packing: inflated marketing copy, wrong clone/badge URLs,
  Contributor Covenant, SECURITY policy with invented SLAs, issue/PR templates,
  and leftover scratch script `fix_syntax.py`.

### Changed

- README rewritten to describe the real dispatcher (no “114+ utilities in this
  repo” claim).
- Repo metadata URLs updated to `RICHPROPJC/sovereign-omni-tool`.
- Softened crate/package copy that overstated maturity and scope.

## [1.0.0] — 2025-04-07

Portable tool discovery, `sov list --json`, working `limit-rate`, MCP description
loading from `arsenal_dump.json`, unit tests, MIT license, CI, and
`pyproject.toml` for the Python MCP wrapper. Hardcoded absolute paths removed
from the dispatcher and `sov_mcp.py`.

## [0.1.0]

Initial dispatcher, MCP helper, and arsenal metadata dump.
