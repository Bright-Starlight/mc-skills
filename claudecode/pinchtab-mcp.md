# PinchTab With Claude Code

This note documents how to configure Claude Code CLI to use PinchTab over MCP.

## Prerequisites

- `pinchtab` is installed
- `pinchtab server` is running
- you have the PinchTab bearer token if auth is enabled

Get the token:

```bash
pinchtab config token
```

## Register In Claude Code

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

## Notes

- prefer the Claude Code MCP commands over writing ad-hoc config by hand
- `pinchtab mcp` is the launched stdio server, while the underlying browser service still needs a reachable `pinchtab server`
- if requests fail with `401`, re-check `PINCHTAB_TOKEN`
