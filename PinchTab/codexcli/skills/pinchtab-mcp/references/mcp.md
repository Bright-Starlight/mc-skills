# Configure MCP

Use this reference when the user wants an MCP client to control PinchTab.

## Required startup order

1. Start PinchTab:

```bash
pinchtab server
```

2. Start MCP:

```bash
pinchtab mcp
```

## Codex CLI

Add PinchTab as a stdio MCP server:

```bash
codex mcp add pinchtab --env PINCHTAB_TOKEN=your-token-here -- pinchtab mcp
```

If no token is required:

```bash
codex mcp add pinchtab -- pinchtab mcp
```

Inspect configured MCP servers:

```bash
codex mcp list
codex mcp get pinchtab
```

Remove the registration:

```bash
codex mcp remove pinchtab
```

## Claude Code

Add PinchTab as a stdio MCP server:

```bash
claude mcp add-json pinchtab "{\"type\":\"stdio\",\"command\":\"pinchtab\",\"args\":[\"mcp\"],\"env\":{\"PINCHTAB_TOKEN\":\"your-token-here\"}}"
```

Verify:

```bash
claude mcp get pinchtab
claude mcp list
```

Remove:

```bash
claude mcp remove pinchtab
```

## Claude Desktop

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

## Cursor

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
