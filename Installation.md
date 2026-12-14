# Installation

The latest published release is [v0.14.0](https://github.com/yinnho/diting/releases/tag/v0.14.0). The installer resolves GitHub's latest release, so it installs v0.14.0 until a newer release is published.

## Installer

Download the script, read it, then run it. The installer picks the platform, checks the SHA-256, and runs `diting doctor`.

```bash
curl -fsSL https://raw.githubusercontent.com/yinnho/diting/main/install.sh -o install.sh
less install.sh && sh install.sh
```

Supported targets include macOS (Apple Silicon and Intel), Linux (x86_64 and arm64), and Windows via git-bash.

Release archives are also on the [latest release](https://github.com/yinnho/diting/releases/latest).

## Build from source

```bash
cargo build --release --features stealth,screenshot
```

## Start and check

`diting` listens on `0.0.0.0:8089`. From the same machine, call it at `http://127.0.0.1:8089`.

```bash
diting
curl -sS http://127.0.0.1:8089/health
```

`GET /doctor` reports which capabilities are compiled in, such as screenshot and stealth.

## First calls

```bash
curl -sS -X POST http://127.0.0.1:8089/fetch \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","format":"markdown"}'

curl -sS -X POST http://127.0.0.1:8089/search \
  -H 'Content-Type: application/json' \
  -d '{"q":"rust information engine","max_results":5}'
```

More install notes: [INSTALL.md](https://github.com/yinnho/diting/blob/main/INSTALL.md) and [llms-install.md](https://github.com/yinnho/diting/blob/main/llms-install.md).
