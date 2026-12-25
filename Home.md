# Diting

**Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary.** Built-in V8 (`rusty_v8`) and an owned HTTP/TLS/CSS/layout/CPU-paint/crypto stack. Zero Chromium, zero Docker, zero Node.js.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a hosted multi-tenant browser platform.

The latest published release is **[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)** (Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158; 5-platform prebuilt binaries: macOS Apple Silicon arm64, Linux x86_64 gnu & static musl, Linux arm64 musl, Windows x86_64; Homebrew tap `brew install yinnho/tap/diting`; Scoop `yinnho/scoop-bucket`; AUR `diting-bin`; official MCP Registry `io.github.yinnho/diting@0.19.0`).

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-en.png" width="760" alt="Where each agent browser is strong: Diting v0.18 vs Crawl4AI, Lightpanda, Chrome/Playwright, Firecrawl, and Browser Use across 7 real-world dimensions.">
</p>


[![Diting v0.19.0 — 103 Milliseconds (Rust 1.101.0 + V8 15.8 / Chrome 158, Zero Chromium)](https://diting.aginx.net/videos/v0190-film-b-103ms.gif)](https://diting.aginx.net/videos/diting-v0190-film-b-103-milliseconds-en.mp4)

*v0.19.0 Launch Films: [**103 Milliseconds (28s)**](https://diting.aginx.net/videos/diting-v0190-film-b-103-milliseconds-en.mp4) · [Inside One Binary (32s)](https://diting.aginx.net/videos/diting-v0190-film-a-inside-one-binary-en.mp4) · [10 Agents, 56 MB (34s)](https://diting.aginx.net/videos/diting-v0190-film-c-10-agents-56mb-en.mp4)*

## Start here

- [Installation](Installation)
- [HTTP API & Firecrawl v1/v2](HTTP-API)
- [CDP and Playwright](CDP-and-Playwright)
- [WebMCP & Built-in MCP Stdio](WebMCP)
- [Benchmarks](Benchmarks)
- [Upstream WPT Tier-A (v0.19.0)](Upstream-WPT-Tier-A-v0.19.0)
- [Reports](Reports)
- [中文首页](Home.zh-CN)

## Protocol faces

HTTP, Firecrawl v1/v2, CDP, and native WebMCP share port `8089` — and `diting mcp` runs a built-in 16-tool MCP stdio server directly from the same binary:

- **HTTP & Firecrawl v1/v2.** Start `diting` and call plain REST (`/fetch`, `/search`, `/session/*`, `/flow/run`) or drop-in Firecrawl endpoints (`/v1/scrape`, `/v1/search`, `/v1/map`, plus `/v2/*` aliases) on `http://127.0.0.1:8089`.
- **Built-in 16-tool MCP Stdio (`diting mcp`).** Zero-Node.js JSON-RPC 2.0 MCP server exposing `diting_fetch` (citations/chunks/tables/`disable_css`/`wait_ms`), `diting_download` (symlink-safe binary download), `diting_search`, `diting_map`, stateful sessions, and WebMCP (`io.github.yinnho/diting` on the official MCP Registry).
- **CDP.** Playwright attaches directly via `chromium.connectOverCDP("http://127.0.0.1:8089")` (including `browser.new_context()`), with **62 / 62 (100%)** runnable CDP smoke groups passing.
- **Native WebMCP (enabled by default).** Imperative `document.modelContext`, declarative HTML `<form toolname="...">` zero-JS form tools, and CDP `WebMCP` domain (`71 / 71` at 60s).

## Highlights in v0.18.4 – v0.19.0

- **Independent third-party [WebStone](https://webstone.lexmount.io/?track=webfetch) #1 across two tracks (measured by maintainers on `v0.18.2`):** **#1 of 6 browsers on WebMainBench (545 frozen pages)** at **67.53 overall** (`+12.00` over Moli `55.53`, `+17.67` over Chromium 156 `49.86`, `+20.26` over Lightpanda `47.27`; Formulas `86.70`, p50 `103 ms` = `4.4×` faster than Moli & `14.2×` faster than Chromium, [`webstone-site#56`](https://github.com/lexmount/webstone-site/pull/56#issuecomment-7979093738)), and **#1 of all 6 local configurations on LexBench Web Fetch (532 live tasks)** at **69.2% Full content** / **83.3% Main content** ([`webstone#515`](https://github.com/lexmount/webstone/pull/515)).
- **Rust 1.101.0 + Edition 2024 + V8 15.8 (Chrome 158) & 5.25× SPA perf (`v0.19.0`):** Upgrades all 15 house crates to **Rust 1.101.0** / **Edition 2024** / Cargo `resolver = "3"` with zero-leak `trim-paths = "object"` release builds and upgrades the embedded JS engine to **`rusty_v8 158.1.0`** (**V8 `15.8.62.23`**). Cuts **Tailwind 4K** `570.6 ms → 108.7 ms` (**5.25×**), **`dispatchEvent` 5K** `192.63 ms → 19.25 ms` (**10.0×**), **`getComputedStyle` 1500** `39.75 ms → 15.75 ms` (**2.52×**), and **Reflow 5×** `108.4 ms → 67.5 ms` (**-37.7%**) with `77.0 ms` cold start and `11.3 ms` PNG screenshots.
- **Official upstream WPT Tier-A 47-suite breakthrough (`v0.19.0`, `@ 006e026e82`):** **9,394 / 10,167 cases (92.40%, +445 vs. `v0.18.4` with 0 regressions, +4,932 vs. baseline)** and **1,462,750 / 1,471,188 subtests (99.43%)** in **14m33s (-21.9% faster)** — **11 suites at 100%** (adding `workers` 236/236 and `cors` 25/25 alongside `WebCryptoAPI` 338/338 and `url` 79/79), **36 suites >= 90%**, **41 suites >= 80%**, non-`encoding` 46 suites **91.36%** ([interactive scorecard](https://diting.aginx.net/wpt.html) · [full breakdown](Upstream-WPT-Tier-A-v0.19.0) · [`wptreport.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz)). Curated 47-suite subset, not the full WPT repo.
- **4-realm isolated-world parity, Playwright non-blocking click/file-chooser & `diting setup` (`v0.18.5`–`v0.19.0`):** Seals cross-realm membrane invariants across main world, CDP isolated worlds, child `<iframe>` realms, and Workers (`scripts/gate_realm.py`); adds native `diting#g:fcQueue` file-chooser drain, `<input type="file">` click activation, bounded parser-media loads, and a 25ms deferred link-nav grace window so Playwright post-click `CallOn`/`ReleaseObject`/`Page.enable` never stall behind slow navigations (WebStone Headless L2 **181/181**, L1 `raw_cdp` **374/375**, Playwright **133/133**); plus one-command `diting setup <client>` for 7 MCP clients.
- **Round 3 full-codebase security, isolation & quality hardening (50/50 Waves Q–T, `v0.18.4`):** Closes all 11 P0 UB/sandbox/DoS findings (`NodeList` internal-field count, `v8::Private` `swCspMeta`/`BroadcastChannel`, 3 iframe sandbox escapes, safe HTTP/1.1 parser, `foreground::drain` watchdog, UTF-8 & recursion guards), all 24 P1 isolation/concurrency/SSRF/observer/single-stack findings, and all 15 P2 improvements (symlink-safe `diting_download`, SVG/`data:` `<img>` rasterization, 10 hotspots split, full feature-matrix CI).
- **Large ES module graphs, `disable_css`/`wait_ms`, multi-session isolation & 100× CSSOM custom properties (`v0.18.2`–`v0.18.3`):** Lifts ESM concurrency `64 → 1024` (24-wire semaphore), fixes cross-origin CDN `Origin` CORS and `<link rel="modulepreload">`, adds `disable_css`/`wait_ms` to `/fetch` & `diting_fetch` (cutting LexBench Web Fetch timeouts by 67%), caches `:root` custom-property enumeration per DOM epoch (104×–125× faster), eliminates cross-context `SharedIsolate` leakage, and adds `diting_net::hedge` failover to `flow http`.
- **Real per-iframe `v8::Context` realms, static `x86_64-linux-musl` & native V8 kernel (`v0.17.0`–`v0.18.0`):** Genuine per-iframe child `v8::Context` realms; 16-wave single-stack consolidation; zero-dependency static Linux x86_64 musl binary; native Rust `BinaryHeap` event loop; `6.56×` faster DOM1500, `12.99×` faster `getComputedStyle`, and 3 real SPAs CPU `-53.5%` / wall `-46.4%`.
- **7.1–7.2 MB cold physical footprint & `1→N` V8 pooling (`v0.16.3` baseline):** `11.8–11.9 MB` cold RSS, 10 concurrent V8 sessions in `56.2–67.5 MB` (`+3.74–5.00 MB/session`), full 3,077-node GitHub SPA at `84.9 MB` reclaiming flat to `23.6–25.0 MB` across 4 sequential heavy SPAs (see [Benchmarks](Benchmarks)).
- **Drop-in Firecrawl v1/v2, 16-tool `diting mcp`, native WebMCP & `-92.0%` agent tokens:** Numbered-citation Markdown (`format: "citations"`), heading-aware RAG `chunks`, HTML `tables` JSON, 21-engine meta-search, and 0-token replayable Flows.

Engineering deep dives: [88.02% Across 47 Upstream WPT Suites in a 7.1 MB Rust + V8 Engine (`v0.18.4`)](https://diting.aginx.net/blog/v0184-en.html) · [Pure-Rust WebCryptoAPI (`v0.16.0`)](https://diting.aginx.net/blog/v0160-en.html) · Source & docs: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
