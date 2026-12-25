# Installation

The latest published release is **[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)** (Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158). The installer resolves GitHub's latest release automatically.

## Homebrew (macOS & Linux — recommended)

```bash
brew install yinnho/tap/diting
```

Official tap: [`yinnho/homebrew-tap`](https://github.com/yinnho/homebrew-tap) (SHA-256 verified release archives for macOS Apple Silicon and Linux `x86_64`/`arm64`).

## One-line installer (all 5 platforms including static Linux x86_64 musl & Windows git-bash)

Download the script, inspect it, then run it. The installer detects your platform, verifies SHA-256 checksums, and runs `diting doctor`.

```bash
curl -fsSL https://raw.githubusercontent.com/yinnho/diting/main/install.sh -o install.sh
less install.sh && sh install.sh
```

Prebuilt 5-platform release archives (`.tar.gz` / `.zip` + `.sha256`) are published on [GitHub Releases](https://github.com/yinnho/diting/releases/latest):

- macOS Apple Silicon (`aarch64-apple-darwin`)
- Linux x86_64 glibc (`x86_64-unknown-linux-gnu`)
- Linux x86_64 static musl (`x86_64-unknown-linux-musl` — zero-dependency, CentOS 7 / Ubuntu 22.04 / Alpine)
- Linux arm64 musl (`aarch64-unknown-linux-musl`)
- Windows x86_64 (`x86_64-pc-windows-msvc`)

*(Intel macOS `x86_64-apple-darwin` prebuilt binaries are no longer built after `v0.17.0`; build from source below or pin `DITING_VERSION=v0.17.0`.)*

## Build from source

The runnable engine binary crate is **`diting-browser`** (not `-p diting`, which is the facade library):

```bash
cargo build --release -p diting-browser --features stealth,screenshot
./target/release/diting
```

## Start, bind address, MCP stdio, and flags

By default, `diting` listens on `0.0.0.0:8089`. Override the bind address with the `DITING_BIND` environment variable (there is no `--port` flag), or start the built-in 16-tool MCP JSON-RPC 2.0 stdio server directly with `diting mcp` (zero Node.js):

```bash
DITING_BIND=127.0.0.1:8089 diting
curl -sS http://127.0.0.1:8089/health
curl -sS http://127.0.0.1:8089/doctor

# One-command MCP setup for Claude Code / Cursor / OpenCode / Codex / Windsurf / VS Code / Claude Desktop
diting setup claude-code

# Or run the built-in 16-tool MCP stdio server directly (official MCP Registry: io.github.yinnho/diting)
diting mcp
```

Useful environment / CLI controls:

- `DITING_BIND=127.0.0.1:8089` — restrict listener to loopback or choose a custom port.
- `DITING_CONTEXTS_PER_ISOLATE=4` — `1→N` V8 Isolate pooling density (`4` default, `8` high-density, `1` strict 1:1 Isolate isolation).
- `DITING_SESSION_PAGE_LIMIT=0` / `DITING_DOMAIN_RATE_PER_MIN=0` — both default to `0` (unlimited) in `v0.17.0` for 24-hour self-hosted workflows; set a positive integer to enforce caps.
- `--disable-webmcp` or `DITING_WEBMCP=0` — turn off native WebMCP (enabled by default).
- `GET /doctor` — inspect compiled capabilities (`screenshot`, `stealth`, `authoring`) and runtime status.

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
