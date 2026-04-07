# PinchTab With Cursor

This note documents how to configure Cursor to use PinchTab over MCP.

## Prerequisites

- `pinchtab` is installed
- `pinchtab server` is running
- you have the PinchTab bearer token if auth is enabled

Get the token:

```bash
pinchtab config token
```

## Config File

Typical path:

- Windows: `~/.cursor/mcp.json`

Example:

```json
{
  "mcpServers": {
    "pinchtab": {
      "command": "pinchtab",
      "args": ["mcp"],
      "env": {
        "PINCHTAB_TOKEN": "your-token-here"
      }
    }
  }
}
```

## Verify

- restart Cursor
- confirm the MCP server appears in Cursor
- if needed, run `pinchtab mcp` manually to check for startup errors

## Troubleshooting

- `401`: token mismatch
- `403`: requested capability is disabled by PinchTab security config
- connection refused: `pinchtab server` is not running
