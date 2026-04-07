# Install PinchTab

Use this reference when the user needs to install, verify, or initialize PinchTab locally.

## Recommended install paths

### macOS / Linux

```bash
curl -fsSL https://pinchtab.com/install.sh | bash
pinchtab --version
```

### Homebrew

```bash
brew install pinchtab/tap/pinchtab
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
curl http://127.0.0.1:9867/health
```

### Build from source

```bash
git clone https://github.com/pinchtab/pinchtab.git
cd pinchtab
go build -o pinchtab ./cmd/pinchtab
./pinchtab --version
```

## Windows notes

- Windows support exists but is best-effort compared with macOS and Linux.
- Prefer direct runs with `pinchtab server` or `pinchtab bridge`.
- Do not assume the daemon workflow is available.

## Initialize config and token

```bash
pinchtab config init
pinchtab config token
pinchtab config path
```
