---
name: pinchtab-mcp
description: Use this skill when the user needs to install PinchTab, retrieve or initialize the API token, configure PinchTab as an MCP server for clients such as Codex CLI, Claude Code, VS Code, or Cursor, or run browser automation through PinchTab CLI/API/MCP. Covers local setup, Windows-safe guidance, common browser actions, Codex CLI and Claude Code MCP registration, and the default security constraints that often block first-time use.
---

# PinchTab MCP

## Overview

Use this skill for three classes of work:

- install or validate a local PinchTab setup
- configure an MCP client to use `pinchtab mcp`
- operate PinchTab for browser navigation, snapshots, interaction, export, or debugging

PinchTab is a local browser control plane, not a browser extension. The normal operator path is:

1. install `pinchtab`
2. start `pinchtab server`
3. start `pinchtab mcp` if an AI client needs MCP
4. use CLI, API, dashboard, or MCP tools against the same local service

## Workflow

### 1. Identify the task

Route the request into one of these buckets:

- install/setup: user does not have `pinchtab` working yet
- MCP config: user wants Claude Code, Cursor, VS Code, Codex CLI, or another MCP client to call PinchTab
- browser operation: user wants to navigate, inspect, click, type, export, or debug
- auth/security: user is blocked by token, `401`, `403`, IDPI, or disabled endpoints

### 2. Build only the needed context

Read these references as needed:

- installation details: [references/install.md](references/install.md)
- MCP config snippets and token flow: [references/mcp.md](references/mcp.md)
- common commands and operating patterns: [references/commands.md](references/commands.md)

### 3. Apply the operating rules

- Prefer local-first setup unless the user explicitly wants remote deployment.
- On Windows, prefer `pinchtab server` or `pinchtab bridge`; do not assume daemon workflows work.
- If the user needs the dashboard token, use `pinchtab config token` first, then `pinchtab config path` if they need the backing file.
- For Codex CLI, prefer `codex mcp add pinchtab --env PINCHTAB_TOKEN=... -- pinchtab mcp` over hand-editing `~/.codex/config.toml`.
- If a feature returns `403`, check whether the relevant security flag is disabled before troubleshooting anything deeper.
- If an MCP client reports `connect refused`, `stopping`, or a failed `connect_profile` call, treat it as potentially transient first and re-check server health with auth before concluding the service is down.
- If page refs such as `e5` stop working after navigation or DOM changes, refresh them with a new snapshot.

## Quick Responses

### Install PinchTab

First verify whether `pinchtab` is already available. If not, use the platform-appropriate install path from [references/install.md](references/install.md).

### Get the API token

Use:

```bash
pinchtab config token
```

That copies `server.token` to the clipboard without printing it. If config has not been initialized yet:

```bash
pinchtab config init
pinchtab config token
```

### Start the local service

```bash
pinchtab server
```

Default address:

```text
http://127.0.0.1:9867
```

### Configure MCP

Start PinchTab first, then run:

```bash
pinchtab mcp
```

Use a client-specific config from [references/mcp.md](references/mcp.md).

### Run the basic browser loop

```bash
pinchtab instance start
pinchtab nav https://example.com
pinchtab snap -i -c
pinchtab click e5
pinchtab type e7 "hello"
pinchtab text
```

## Operating Guidance

### Preferred interaction pattern

For both human operators and AI agents, use this loop:

1. navigate
2. snapshot
3. interact
4. wait if needed
5. snapshot or text again

Prefer:

- `snap -i -c` for finding interactive elements
- `text` for low-token reading
- `screenshot` only when visual confirmation is actually needed

### Common failure modes

- `401`: token mismatch; check `PINCHTAB_TOKEN` vs `server.token`
- `403`: feature disabled by config, often `allowEvaluate`, `allowUpload`, `allowDownload`, or other sensitive endpoint gates
- connection refused: `pinchtab server` is not running or port is wrong
- transient stopping/refused state: some clients may hit PinchTab while an instance or profile is restarting; verify `/health` with the bearer token and check `/profiles/default/instance` before declaring a persistent outage
- ref not found: snapshot refs are stale; run `pinchtab snap -i -c` again
- cannot browse external sites: IDPI allowlist still only permits local domains

### Security defaults that matter

Assume these defaults unless the user changed them:

- bind is local-only
- token should be set
- `evaluate`, `upload`, `download`, `screencast`, and `attach` are restricted or disabled by default
- IDPI is enabled and usually allows local domains only

If the user asks to browse the public internet or enable riskier features, state clearly that this reduces the default security posture.
