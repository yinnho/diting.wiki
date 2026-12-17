# Diting

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary.** Built-in V8 (`rusty_v8`) and an owned HTTP/TLS/CSS/layout/CPU-paint/crypto stack. Zero Chromium, zero Docker, zero Node.js.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a hosted multi-tenant browser platform.

The latest published release is **[v0.16.0](https://github.com/yinnho/diting/releases/tag/v0.16.0)** (5-platform prebuilt binaries: macOS arm64/x86_64, Linux x86_64/arm64-musl, Windows x86_64; Homebrew tap `brew install yinnho/tap/diting`; official MCP Registry `io.github.yinnho/diting`).

## Start here

- [Installation](Installation)
- [HTTP API & Firecrawl v1/v2](HTTP-API)
- [CDP and Playwright](CDP-and-Playwright)
- [WebMCP & Built-in MCP Stdio](WebMCP)
- [Benchmarks](Benchmarks)
- [Upstream WPT Tier-A (v0.16.0)](Upstream-WPT-Tier-A-v0.16.0)
- [Reports](Reports)
- [中文首页](Home.zh-CN)

## Protocol faces

HTTP, Firecrawl v1/v2, CDP, and native WebMCP share port `8089` — and `diting mcp` runs a built-in 15-tool MCP stdio server directly from the same binary:

- **HTTP & Firecrawl v1/v2.** Start `diting` and call plain REST (`/fetch`, `/search`, `/session/*`, `/flow/run`) or drop-in Firecrawl endpoints (`/v1/scrape`, `/v1/search`, `/v1/map`, plus `/v2/*` aliases) on `http://127.0.0.1:8089`.
- **Built-in 15-tool MCP Stdio (`diting mcp`).** Zero-Node.js JSON-RPC 2.0 MCP server exposing `diting_fetch` (citations/chunks/tables), `diting_search`, `diting_map`, stateful sessions, and WebMCP (`io.github.yinnho/diting` on the official MCP Registry).
- **CDP.** Playwright attaches directly via `chromium.connectOverCDP("http://127.0.0.1:8089")` (including `browser.new_context()`), with **62 / 62 (100%)** runnable CDP smoke groups passing.
- **Native WebMCP (enabled by default).** Imperative `document.modelContext`, declarative HTML `<form toolname="...">` zero-JS form tools, and CDP `WebMCP` domain (`71 / 71` at 60s).

## Highlights in v0.16.0

- **Official upstream WPT Tier-A 47-suite core pack (`@ 006e026e82`):** **8,256 / 10,167 cases (81.20%, +897 vs. v0.15.0)** and **1,449,414 / 1,465,330 subtests (98.91%)** in a single unadjusted run ([interactive scorecard](https://diting.aginx.net/wpt.html) · [full breakdown](Upstream-WPT-Tier-A-v0.16.0)). Curated 47-suite subset, not the full WPT repo.
- **100% Pure-Rust `WebCryptoAPI` (338 / 338, 70,992 / 70,992 subtests):** SHA-3/SHAKE/KMAC, ChaCha20-Poly1305, AES-OCB, Argon2, FIPS 203 ML-KEM, and FIPS 204 ML-DSA in 3,308 lines of pure Rust (zero new external crypto crates), plus RFC 8441 HTTP/2 Extended CONNECT WebSockets (`websockets` +148 cases).
- **Token-saving extraction & Firecrawl v1/v2:** `/fetch` supports numbered-citation Markdown (`format: "citations"`), heading-aware RAG `chunks`, structured HTML `tables` JSON, and `exclude_selectors`; Firecrawl SDK clients switch locally by changing only `BASE_URL`.
- **Lazy multi-Isolate preemptible Web Workers:** Each `new Worker(...)` spawns a dedicated OS thread with its own snapshot-restored `v8::Isolate`, preempting infinite loops via `terminate()` in `<= 5 ms` while static/non-Worker pages stay at **~25 MB** cold RSS and **0.00%** idle CPU.
- **Agent context efficiency & 65 rounds of hardening:** Reproducible 10-task agent E2E suite cuts LLM context tokens by **-92.0%** (`1,517` vs `18,907`), and native WebMCP cuts multi-step forms by **-86.8%**.

Engineering deep dive: [Hitting 100% WPT WebCryptoAPI and 4× Faster DOM Mutations](https://diting.aginx.net/blog/v0160-en.html) · Source & docs: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
