# Diting

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary.** Built-in V8 (`rusty_v8`) and an owned HTTP/TLS/CSS/layout/CPU-paint/crypto stack. Zero Chromium, zero Docker, zero Node.js.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a hosted multi-tenant browser platform.

The latest published release is **[v0.18.0](https://github.com/yinnho/diting/releases/tag/v0.18.0)** (5-platform prebuilt binaries: macOS Apple Silicon arm64, Linux x86_64 gnu & static musl, Linux arm64 musl, Windows x86_64; Homebrew tap `brew install yinnho/tap/diting`; Scoop `yinnho/scoop-bucket`; AUR `diting-bin`; official MCP Registry `io.github.yinnho/diting@0.18.0`).

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-en.png" width="760" alt="Where each agent browser is strong: Diting v0.18 vs Crawl4AI, Lightpanda, Chrome/Playwright, Firecrawl, and Browser Use across 7 real-world dimensions.">
</p>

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

## Highlights in v0.18.0

- **Real per-iframe `v8::Context` realms & 16-wave single-stack hardening (Waves A–P):** Retires `with(__scope)` hoisting in favor of genuine per-iframe child `v8::Context` realms (isolated globals/CSP with automatic teardown); completes 16 waves of security, memory-safety, and single-stack consolidation (Fast API/FFI/RefCell borrow gate, CDP/iframe/worker/SSRF isolation, converged V8/ESM/Worker/HTTP/PDF/Screenshot stacks, `GOD_FILE_GRANDFATHER` & `R1B_EXCEPTIONS` zeroed, Windows `current_rss_bytes`).
- **Real-web SPA & micro-frontend parity (Xiaohongshu `ark` & X `x-web`):** Fixes `iframe`/`DOMParser` `replaceChild` & real `DocumentType`; strips bogus `.prototype` from 345 WebIDL interfaces / 1,939 non-constructible methods (fixing Proxy sandbox `Illegal invocation`); aligns WAAPI `getComputedStyle().transform` `matrix(...)` serialization, `currentcolor` recursion, and `cubic-bezier` bisection (100% SHA-256 `x-client-transaction-id` parity); preserves `<link rel="modulepreload">` with spec UTF-8 BOM-only decode for dynamic `<script type="module">` bootloaders; attaches isolated 8 MiB `HttpCache` to interactive sessions.
- **Static `x86_64-unknown-linux-musl` + native V8 kernel overhaul (`v0.17.0`–`v0.17.1`):** Zero-dependency static Linux x86_64 musl release binary (CentOS 7 / Ubuntu 22.04 / Alpine); native Rust `BinaryHeap` event-loop/timer kernel; `6.56×` faster DOM1500 (`120.7 → 18.4 ms`), `12.99×` faster `getComputedStyle`, `5.15×` faster 600-control `/state`, and 3 real SPAs CPU `-53.5%` / wall `-46.4%`; per-`tokio::runtime::Id` HTTP/2 pool isolation, HTTP `/eval` nav-drain, cross-domain iframe SSO fixes, and unlimited self-hosted defaults (`DITING_SESSION_PAGE_LIMIT=0`, `DITING_DOMAIN_RATE_PER_MIN=0`).
- **7.1–7.2 MB cold physical footprint & `1→N` V8 pooling (`v0.16.3` baseline):** `11.8–11.9 MB` cold RSS, 10 concurrent V8 sessions in `56.2–67.5 MB` (`+3.74–5.00 MB/session`), full 3,077-node GitHub SPA at `84.9 MB` reclaiming flat to `23.6–25.0 MB` across 4 sequential heavy SPAs (see [Benchmarks](Benchmarks)).
- **Official upstream WPT Tier-A 47-suite core pack (`v0.16.0`, `@ 006e026e82`):** **8,256 / 10,167 cases (81.20%, +897 vs. v0.15.0)** and **1,449,414 / 1,465,330 subtests (98.91%)** including **100% pure-Rust `WebCryptoAPI` (338 / 338)** ([interactive scorecard](https://diting.aginx.net/wpt.html) · [full breakdown](Upstream-WPT-Tier-A-v0.16.0)). Curated 47-suite subset, not the full WPT repo.
- **Drop-in Firecrawl v1/v2, 15-tool `diting mcp`, native WebMCP & `-92.0%` agent tokens:** Numbered-citation Markdown (`format: "citations"`), heading-aware RAG `chunks`, HTML `tables` JSON, 21-engine meta-search, and 0-token replayable Flows.

Engineering deep dive: [Hitting 100% WPT WebCryptoAPI and 4× Faster DOM Mutations](https://diting.aginx.net/blog/v0160-en.html) · Source & docs: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
