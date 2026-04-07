# PinchTab Overview

PinchTab is a local browser control plane for AI agents and scripts. It is not a browser extension.

Core interfaces:

- CLI
- HTTP API
- MCP server
- Dashboard

Typical local workflow:

1. install `pinchtab`
2. start `pinchtab server`
3. retrieve the token if auth is enabled
4. connect an MCP client with `pinchtab mcp`
5. navigate, snapshot, click, type, export, or debug through the same local service

## Install

### macOS / Linux

```bash
curl -fsSL https://pinchtab.com/install.sh | bash
pinchtab --version
```

### npm

```bash
npm install -g pinchtab
pinchtab --version
```

### Docker

```bash
docker run -d \
  --name pinchtab \
  -p 127.0.0.1:9867:9867 \
  -v pinchtab-data:/data \
  --shm-size=2g \
  pinchtab/pinchtab
```

## Start And Verify

```bash
pinchtab server
curl http://127.0.0.1:9867/health
```

If the server requires auth:

```bash
pinchtab config token
```

That copies `server.token` to the clipboard.

## Common Commands

```bash
pinchtab instance start
pinchtab nav https://example.com
pinchtab snap -i -c
pinchtab click e5
pinchtab type e7 "hello"
pinchtab text
pinchtab screenshot -o page.jpg
pinchtab pdf -o page.pdf
```

## Common Problems

- `401`: token mismatch
- `403`: capability disabled by security config
- `ref not found`: run a fresh snapshot
- cannot browse public sites: IDPI allowlist still restricts domains
