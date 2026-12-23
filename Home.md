# Diting

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary.** Built-in V8 (`rusty_v8`) and an owned HTTP/TLS/CSS/layout/CPU-paint/crypto stack. Zero Chromium, zero Docker, zero Node.js.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a hosted multi-tenant browser platform.

The latest published release is **[v0.18.4](https://github.com/yinnho/diting/releases/tag/v0.18.4)** (5-platform prebuilt binaries: macOS Apple Silicon arm64, Linux x86_64 gnu & static musl, Linux arm64 musl, Windows x86_64; Homebrew tap `brew install yinnho/tap/diting`; Scoop `yinnho/scoop-bucket`; AUR `diting-bin`; official MCP Registry `io.github.yinnho/diting@0.18.4`).

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-en.png" width="760" alt="Where each agent browser is strong: Diting v0.18 vs Crawl4AI, Lightpanda, Chrome/Playwright, Firecrawl, and Browser Use across 7 real-world dimensions.">
</p>

## Start here

- [Installation](Installation)
- [HTTP API & Firecrawl v1/v2](HTTP-API)
- [CDP and Playwright](CDP-and-Playwright)
- [WebMCP & Built-in MCP Stdio](WebMCP)
- [Benchmarks](Benchmarks)
- [Upstream WPT Tier-A (v0.18.4)](Upstream-WPT-Tier-A-v0.18.4)
- [Reports](Reports)
- [中文首页](Home.zh-CN)

## Protocol faces

HTTP, Firecrawl v1/v2, CDP, and native WebMCP share port `8089` — and `diting mcp` runs a built-in 16-tool MCP stdio server directly from the same binary:

- **HTTP & Firecrawl v1/v2.** Start `diting` and call plain REST (`/fetch`, `/search`, `/session/*`, `/flow/run`) or drop-in Firecrawl endpoints (`/v1/scrape`, `/v1/search`, `/v1/map`, plus `/v2/*` aliases) on `http://127.0.0.1:8089`.
- **Built-in 16-tool MCP Stdio (`diting mcp`).** Zero-Node.js JSON-RPC 2.0 MCP server exposing `diting_fetch` (citations/chunks/tables/`disable_css`/`wait_ms`), `diting_download` (symlink-safe binary download), `diting_search`, `diting_map`, stateful sessions, and WebMCP (`io.github.yinnho/diting` on the official MCP Registry).
- **CDP.** Playwright attaches directly via `chromium.connectOverCDP("http://127.0.0.1:8089")` (including `browser.new_context()`), with **62 / 62 (100%)** runnable CDP smoke groups passing.
- **Native WebMCP (enabled by default).** Imperative `document.modelContext`, declarative HTML `<form toolname="...">` zero-JS form tools, and CDP `WebMCP` domain (`71 / 71` at 60s).

## Highlights in v0.18.1 – v0.18.4

- **Official upstream WPT Tier-A 47-suite breakthrough (`v0.18.4`, `@ 006e026e82`):** **8,949 / 10,167 cases (88.02%, +486 vs. `v0.18.1`, +693 vs. `v0.16.0`, +4,487 vs. baseline)** and **1,459,500 / 1,469,277 subtests (99.33%)** in **18m38s (-19.7% faster)** — **9 suites at 100%** (incl. pure-Rust `WebCryptoAPI` 338/338 and **`url` 79/79**), **29 suites >= 90%**, **37 suites >= 80%**, non-`encoding` 46 suites **86.35%** ([interactive scorecard](https://diting.aginx.net/wpt.html) · [full breakdown](Upstream-WPT-Tier-A-v0.18.4)). Curated 47-suite subset, not the full WPT repo.
- **Round 3 full-codebase security, isolation & quality hardening (50/50 Waves Q–T, `v0.18.4`):** Closes all 11 P0 UB/sandbox/DoS findings (`NodeList` internal-field count, `v8::Private` `swCspMeta`/`BroadcastChannel`, 3 iframe sandbox escapes, safe HTTP/1.1 parser, `foreground::drain` watchdog, UTF-8 & recursion guards), all 24 P1 isolation/concurrency/SSRF/observer/single-stack findings, and all 15 P2 improvements (symlink-safe `diting_download`, SVG/`data:` `<img>` rasterization, 10 hotspots split, full feature-matrix CI).
- **Large ES module graphs, `disable_css`/`wait_ms`, multi-session isolation & 100× CSSOM custom properties (`v0.18.2`–`v0.18.3`):** Lifts ESM concurrency `64 → 1024` (24-wire semaphore), fixes cross-origin CDN `Origin` CORS and `<link rel="modulepreload">`, adds `disable_css`/`wait_ms` to `/fetch` & `diting_fetch` (cutting LexBench Web Fetch timeouts by 67%), caches `:root` custom-property enumeration per DOM epoch (104×–125× faster), eliminates cross-context `SharedIsolate` leakage, and adds `diting_net::hedge` failover to `flow http`.
- **Real per-iframe `v8::Context` realms, static `x86_64-linux-musl` & native V8 kernel (`v0.17.0`–`v0.18.0`):** Genuine per-iframe child `v8::Context` realms; 16-wave single-stack consolidation; zero-dependency static Linux x86_64 musl binary; native Rust `BinaryHeap` event loop; `6.56×` faster DOM1500, `12.99×` faster `getComputedStyle`, and 3 real SPAs CPU `-53.5%` / wall `-46.4%`.
- **7.1–7.2 MB cold physical footprint & `1→N` V8 pooling (`v0.16.3` baseline):** `11.8–11.9 MB` cold RSS, 10 concurrent V8 sessions in `56.2–67.5 MB` (`+3.74–5.00 MB/session`), full 3,077-node GitHub SPA at `84.9 MB` reclaiming flat to `23.6–25.0 MB` across 4 sequential heavy SPAs (see [Benchmarks](Benchmarks)).
- **Drop-in Firecrawl v1/v2, 16-tool `diting mcp`, native WebMCP & `-92.0%` agent tokens:** Numbered-citation Markdown (`format: "citations"`), heading-aware RAG `chunks`, HTML `tables` JSON, 21-engine meta-search, and 0-token replayable Flows.

Engineering deep dives: [88.02% Across 47 Upstream WPT Suites in a 7.1 MB Rust + V8 Engine (`v0.18.4`)](https://diting.aginx.net/blog/v0184-en.html) · [Pure-Rust WebCryptoAPI (`v0.16.0`)](https://diting.aginx.net/blog/v0160-en.html) · Source & docs: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
