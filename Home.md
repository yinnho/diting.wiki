# Diting

**The information engine built for AI agents.** One Rust binary, built-in V8 (`rusty_v8`), and its own HTTP/TLS/CSS/layout/CPU-paint stack. Zero Chromium, zero Docker.

Diting is built for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine — not a pixel-identical Chrome replacement and not a hosted browser platform.

The latest published release is **[v0.15.0](https://github.com/yinnho/diting/releases/tag/v0.15.0)** (5-platform prebuilt binaries: macOS arm64/x86_64, Linux x86_64/arm64-musl, Windows x86_64).

## Start here

- [Installation](Installation)
- [HTTP API](HTTP-API)
- [CDP and Playwright](CDP-and-Playwright)
- [WebMCP](WebMCP)
- [Benchmarks](Benchmarks)
- [Upstream WPT Tier-A (v0.15.0)](Upstream-WPT-Tier-A-v0.15.0)
- [Reports](Reports)
- [中文首页](Home.zh-CN)

## Protocol faces

HTTP and CDP are current protocol faces on the same port (`8089`), and native WebMCP is enabled by default.

- **HTTP.** Start `diting` and call plain REST on `http://127.0.0.1:8089`. Any HTTP client or agent tool can use it.
- **CDP.** Playwright attaches directly via `chromium.connectOverCDP("http://127.0.0.1:8089")` (including `browser.new_context()`), with **62 / 62 (100%)** runnable CDP smoke groups passing in `v0.15.0`.
- **Native WebMCP.** Imperative `document.modelContext`, declarative HTML `<form toolname="...">` zero-JS form tools, and CDP `WebMCP` domain (`71 / 71` at 60s). Note: native WebMCP is not itself a native MCP server; the repo includes a zero-dependency MCP JSON-RPC 2.0 stdio bridge (`examples/webmcp-demo/mcp_server.mjs`).

## Highlights in v0.15.0

- **Lazy multi-Isolate preemptible Web Workers:** Each `new Worker(...)` spawns a dedicated OS thread with its own snapshot-restored `v8::Isolate`, preempting infinite loops via `terminate()` in `<= 5 ms` while static/non-Worker pages spawn zero worker threads (**23.38 MB** cold `/health` RSS, **0.00%** idle CPU).
- **Official upstream WPT Tier-A 47-suite core pack (`@ 006e026e82`):** **7,359 / 10,167 cases (72.38%)** and **1,429,688 / 1,462,366 subtests (97.77%)** in a single unadjusted run ([full 47-suite scorecard](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md)). This is a curated 47-suite subset, not the full WPT repo.
- **Agent context efficiency:** Reproducible 10-task agent E2E suite runs in <5s with **10 / 10** completion, **-92.0% LLM context tokens** (`1,517` vs `18,907`), and **-86.8%** tokens via native WebMCP.
- **65 rounds of engine-wide security hardening:** Bounded recursion across V8/WebIDL/DOM/CSS/layout/XPath walkers, OOM amplification caps, `v8::Private` internal flag sealing, post-DNS SSRF validation, and strict CSP3/Trusted Types/origin isolation.
- **21-engine native meta-search, 0-token Flow replay, CPU screenshots, and document/video export** (HTML to PDF/PPTX/DOCX/MP4).

Source and route details: [README](https://github.com/yinnho/diting/blob/main/README.md), [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md), [SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md), [Discussions](https://github.com/yinnho/diting/discussions).

Apache-2.0.
