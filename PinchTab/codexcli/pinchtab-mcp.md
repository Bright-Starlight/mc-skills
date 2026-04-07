# PinchTab With Codex CLI

This note documents how to register PinchTab as an MCP server for Codex CLI.

## Prerequisites

- `pinchtab` is installed
- `pinchtab server` is running
- you have the PinchTab bearer token if auth is enabled

Retrieve the token:

```bash
pinchtab config token
```

## Register In Codex CLI

If the PinchTab server requires a token:

```bash
codex mcp add pinchtab --env PINCHTAB_TOKEN=your-token-here -- pinchtab mcp
```

If the target server does not require auth:

```bash
codex mcp add pinchtab -- pinchtab mcp
```

## Verify

```bash
codex mcp list
codex mcp get pinchtab
```

Expected shape:

```text
transport: stdio
command: pinchtab
args: mcp
```

## Remove

```bash
codex mcp remove pinchtab
```

## Notes

- prefer `codex mcp add` instead of editing `~/.codex/config.toml` by hand
- `pinchtab mcp` is only the MCP adapter; the underlying `pinchtab server` still needs to be reachable
- if requests fail with `401`, re-check `PINCHTAB_TOKEN`
