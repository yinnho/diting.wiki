# Diting

**面向 AI Agent 的本地单二进制 Rust + V8 信息引擎，零 Chromium 平替 Firecrawl 与 Playwright。** 内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制/纯 Rust 加密栈。零 Chromium，零 Docker，零 Node.js。

Diting 面向需要看、读、找、操作和记住页面的 Agent，坚持本地/自托管单二进制路线，不另开托管浏览器云平台。

当前最新正式发布版本是 **[v0.17.0](https://github.com/yinnho/diting/releases/tag/v0.17.0)**（五平台预编译包、Homebrew `brew install yinnho/tap/diting`、Scoop `yinnho/scoop-bucket`、AUR `diting-bin`、官方 MCP Registry `io.github.yinnho/diting@0.17.0`）。

## 从这里开始

- [安装](Installation)
- [HTTP API 与 Firecrawl v1/v2](HTTP-API)
- [CDP 与 Playwright](CDP-and-Playwright)
- [WebMCP 与内置 MCP Stdio](WebMCP)
- [基准数据](Benchmarks)
- [官方上游 WPT Tier-A 47 套件实测（v0.16.0）](Upstream-WPT-Tier-A-v0.16.0)
- [图表与报告](Reports.zh-CN)
- [English home](Home)

## 协议面

HTTP、Firecrawl v1/v2、CDP 与原生 WebMCP 共用同一 `:8089` 端口，同一二进制还可直接以 `diting mcp` 启动内置 15 工具 MCP 服务：

- **HTTP 与 Firecrawl v1/v2。** 启动 `diting` 后即可调用普通 REST（`/fetch`、`/search`、`/session/*`、`/flow/run`）或兼容 Firecrawl 的 `/v1/scrape`、`/v1/search`、`/v1/map`（含 `/v2/*` 别名）。
- **内置 15 工具 MCP Stdio（`diting mcp`）。** 零 Node.js 启动标准 JSON-RPC 2.0 MCP 服务，开箱提供 `diting_fetch`（编号引用/RAG 分块/表格 JSON）、`diting_search`、`diting_map`、会话交互与 WebMCP。
- **CDP。** Playwright 可通过 `chromium.connectOverCDP("http://127.0.0.1:8089")` 直接接入（含 `browser.new_context()`），可运行 CDP 冒烟测试 **62 / 62（100%）** 通过。
- **原生 WebMCP（默认开启）。** 支持命令式 `document.modelContext`、声明式 HTML `<form toolname="...">` 零 JS 表单工具与 CDP `WebMCP` 域（60s 档 **71 / 71**）。

## v0.17.0 核心亮点

- **纯原生 V8 内核重构（DOM 快 `6.56×`、`getComputedStyle` 快 `12.99×`、自研 `unsafe` `-64.2%`）**：拆分纯 V8 `diting_runtime` 与原生 `diting_webidl`，32/32 项内核旧债机审清零（`webidl`/`js`/`page` 平台 JS Blob `56 → 0`，业务 `WeakMap` `125 文件 → 0` 迁至 `InternalField` + `NativeArena` + `v8::Private`，ops `serde_json` `104 → 0`，实时 `globalThis.__diting_*` `379 → 5`，`DomHost` 收敛为 39 方法 `LayoutStyleHost`，自研生产 `unsafe` `260 → 93` 且 100% 标注 `SAFETY` 契约）。Release 实测：DOM1500 `120.7 → 18.4 ms`（`6.56×`，CPU `-71.8%`）、600 控件 `/state` `5.15×`、3 个真实 SPA 墙钟 `-46.4%` / CPU `-53.5%`。
- **7×24 多会话生产级加固与默认无限频**：按 `tokio::runtime::Id` 隔离 HTTP/2 连接池并在退出前清理（根治多会话跨 worker 卡死）、重启单调会话 ID 水位线、无损 `__Host-`/`host_only` Cookie（`cookies_v2`）与 `Page::init_js` 内 `<script>` 执行前原生 Web Storage 恢复、单次原生 `LoginSnapshot` RPC 与 `FuturesUnordered` 并发关机刷盘；自托管默认放开双限频（`DITING_SESSION_PAGE_LIMIT=0`、`DITING_DOMAIN_RATE_PER_MIN=0`，均可按需设正数开启）。
- **7.1–7.2 MB 冷启动物理内存与 `1→N` V8 池化（`v0.16.3` 实测基线）**：`11.8–11.9 MB` 冷启动 RSS，10 并发 V8 会话仅 `56.2–67.5 MB`（单会话 `+3.74–5.00 MB`），完整 3,077 节点 GitHub SPA `84.9 MB`、连续 4 个重型 SPA 关闭后平直回落 `23.6–25.0 MB`（详见 [基准数据](Benchmarks)）。
- **官方上游 WPT Tier-A 47 套件实测（`v0.16.0`，`@ 006e026e82`）**：单次无重试通过 **8,256 / 10,167（81.20%，较 v0.15.0 +897 题）**、子断言 **98.91%**，其中纯 Rust `WebCryptoAPI` **338 / 338（100%）**（[交互看板](https://diting.aginx.net/wpt.html) · [47 套件明细](Upstream-WPT-Tier-A-v0.16.0)）。明确说明：这是精选 47 套件核心子集，不是完整上游 WPT 全仓库。
- **Firecrawl v1/v2 平替、15 工具 `diting mcp` 与省 92.0% Token**：支持编号引用 Markdown（`format: "citations"`）、按标题 RAG `chunks`、HTML 表格 JSON、21 引擎中文优先元搜索与 0-Token Flow 重放。

工程深度复盘：[纯 Rust 拿下 100% WebCryptoAPI 与 4× DOM 变异热路径优化](https://diting.aginx.net/blog/v0160-zh.html) · 文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
