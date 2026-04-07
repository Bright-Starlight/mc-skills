# PinchTab With Claude Desktop

This note documents how to configure Claude Desktop to use PinchTab over MCP.

## Prerequisites

- `pinchtab` is installed
- `pinchtab server` is running
- you have the PinchTab bearer token if auth is enabled

Get the token:

```bash
pinchtab config token
```

## Config File

Typical config path:

- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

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

## Startup Order

```bash
pinchtab server
pinchtab mcp
```

In normal client usage, Claude Desktop launches the MCP process from the config entry.

## Troubleshooting

- no server appears: verify config path and restart Claude Desktop
- `401`: token mismatch
- `403`: requested capability is disabled by PinchTab security config
- connection refused: `pinchtab server` is not running
