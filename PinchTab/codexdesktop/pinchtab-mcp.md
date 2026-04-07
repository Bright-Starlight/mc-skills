# PinchTab With Codex Desktop

This note documents the practical setup path for Codex desktop or IDE-style usage when the local machine already uses Codex MCP configuration.

## Recommended approach

Use the local Codex MCP registration flow:

```bash
codex mcp add pinchtab --env PINCHTAB_TOKEN=your-token-here -- pinchtab mcp
```

Then verify:

```bash
codex mcp list
codex mcp get pinchtab
```

## Why this path

PinchTab exposes a stdio MCP server through:

```bash
pinchtab mcp
```

On machines where Codex desktop or IDE workflows rely on the same local Codex configuration, registering the MCP server with `codex mcp add` is the most reliable path because it avoids hand-editing config files.

## Prerequisites

- `pinchtab` is installed
- `pinchtab server` is running
- you have the PinchTab bearer token if auth is enabled

Get the token:

```bash
pinchtab config token
```

## Troubleshooting

- `401`: token mismatch
- `403`: capability disabled by PinchTab security config
- connection refused: `pinchtab server` is not running
- MCP not visible: re-check the local Codex MCP registration
