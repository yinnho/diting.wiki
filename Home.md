# Diting

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary.** Built-in V8 (`rusty_v8`) and an owned HTTP/TLS/CSS/layout/CPU-paint/crypto stack. Zero Chromium, zero Docker, zero Node.js.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a hosted multi-tenant browser platform.

The latest published release is **[v0.17.0](https://github.com/yinnho/diting/releases/tag/v0.17.0)** (4-platform prebuilt binaries: macOS Apple Silicon arm64, Linux x86_64/arm64-musl, Windows x86_64; Homebrew tap `brew install yinnho/tap/diting`; Scoop `yinnho/scoop-bucket`; AUR `diting-bin`; official MCP Registry `io.github.yinnho/diting@0.17.0`).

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

## Highlights in v0.17.0

- **Native V8 kernel overhaul (`6.56×` faster DOM, `12.99×` faster `getComputedStyle`, `-64.2%` house `unsafe`):** Un-inverted engine crates into pure-V8 `diting_runtime` + native `diting_webidl`, cleared 32/32 audited debt items (0 embedded platform JS blobs across `webidl`/`js`/`page`, 0 business `WeakMap`s via V8 `InternalField` + `NativeArena` + `v8::Private`, 0 `serde_json` ops, live `globalThis.__diting_*` `379 → 5`, `DomHost` retired to 39-method `LayoutStyleHost`, house production `unsafe` `260 → 93` with 100% `SAFETY` invariants). Verified Release gains: DOM1500 `120.7 → 18.4 ms` (`6.56×`, CPU `-71.8%`), 600-control `/state` `5.15×`, 3 real SPAs wall-clock `-46.4%` / CPU `-53.5%`.
- **24/7 multi-session production hardening & unlimited self-hosted defaults:** Per-`tokio::runtime::Id` HTTP/2 pool isolation with runtime teardown flushes (eliminating cross-worker H2 stalls), monotonic session ID watermarks across restarts, lossless `__Host-`/`host_only` cookies (`cookies_v2`) + pre-script native Web Storage in `Page::init_js`, atomic single-RPC `LoginSnapshot` + concurrent `FuturesUnordered` shutdown flushes, and unlimited default self-hosted budgets (`DITING_SESSION_PAGE_LIMIT=0`, `DITING_DOMAIN_RATE_PER_MIN=0`, both opt-in).
- **7.1–7.2 MB cold physical footprint & `1→N` V8 pooling (`v0.16.3` baseline):** `11.8–11.9 MB` cold RSS, 10 concurrent V8 sessions in `56.2–67.5 MB` (`+3.74–5.00 MB/session`), full 3,077-node GitHub SPA at `84.9 MB` reclaiming flat to `23.6–25.0 MB` across 4 sequential heavy SPAs (see [Benchmarks](Benchmarks)).
- **Official upstream WPT Tier-A 47-suite core pack (`v0.16.0`, `@ 006e026e82`):** **8,256 / 10,167 cases (81.20%, +897 vs. v0.15.0)** and **1,449,414 / 1,465,330 subtests (98.91%)** including **100% pure-Rust `WebCryptoAPI` (338 / 338)** ([interactive scorecard](https://diting.aginx.net/wpt.html) · [full breakdown](Upstream-WPT-Tier-A-v0.16.0)). Curated 47-suite subset, not the full WPT repo.
- **Drop-in Firecrawl v1/v2, 15-tool `diting mcp`, native WebMCP & `-92.0%` agent tokens:** Numbered-citation Markdown (`format: "citations"`), heading-aware RAG `chunks`, HTML `tables` JSON, 21-engine meta-search, and 0-token replayable Flows.

Engineering deep dive: [Hitting 100% WPT WebCryptoAPI and 4× Faster DOM Mutations](https://diting.aginx.net/blog/v0160-en.html) · Source & docs: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
