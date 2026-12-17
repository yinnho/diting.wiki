# Diting

**面向 AI Agent 的本地单二进制 Rust + V8 信息引擎，零 Chromium 平替 Firecrawl 与 Playwright。** 内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制/纯 Rust 加密栈。零 Chromium，零 Docker，零 Node.js。

Diting 面向需要看、读、找、操作和记住页面的 Agent，坚持本地/自托管单二进制路线，不另开托管浏览器云平台。

当前最新正式发布版本是 **[v0.16.0](https://github.com/yinnho/diting/releases/tag/v0.16.0)**（五平台预编译包、Homebrew `brew install yinnho/tap/diting`、官方 MCP Registry `io.github.yinnho/diting`）。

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

## v0.16.0 核心亮点

- **官方上游 WPT Tier-A 47 套件实测（`@ 006e026e82`）**：单次无重试通过 **8,256 / 10,167（81.20%，较 v0.15.0 +897 题）**、子断言 **1,449,414 / 1,465,330（98.91%）**（[交互看板](https://diting.aginx.net/wpt.html) · [47 套件明细](Upstream-WPT-Tier-A-v0.16.0)）。明确说明：这是精选 47 套件子集，不是完整上游 WPT 全仓库。
- **纯 Rust `WebCryptoAPI` 100% 满分（338 / 338，70,992 / 70,992 子断言）**：零新增外部加密 crate，用 3,308 行纯 Rust 实现 SHA-3/SHAKE/KMAC、ChaCha20-Poly1305、AES-OCB、Argon2、FIPS 203 ML-KEM 与 FIPS 204 ML-DSA；另落地 RFC 8441 HTTP/2 WebSockets（`websockets` +148 题）。
- **省 Token 提取与 Firecrawl v1/v2 平替**：`/fetch` 支持编号引用 Markdown（`format: "citations"`）、按标题 RAG `chunks`、HTML 表格 JSON 与 `exclude_selectors`；Firecrawl SDK 仅改 `BASE_URL` 即可本地切换。
- **多 Isolate 可抢占 Web Workers 与 4× DOM 热路径优化**：冷启动 ~25 MB、空载 CPU 0.00%，`terminate()` ≤5 ms 抢占终止；单次 `ScanPayload` 位掩码消除了 5 处 V8↔Rust 跨桥开销。
- **Agent 降本与多合一输出**：10 项多步 Agent 基准省 **92.0% Token**（1,517 vs 18,907），原生 WebMCP 省 **86.8%**；内置 21 引擎中文优先元搜索、0-Token Flow 重放与 HTML → PDF/PPTX/DOCX/MP4 导出。

工程深度复盘：[纯 Rust 拿下 100% WebCryptoAPI 与 4× DOM 变异热路径优化](https://diting.aginx.net/blog/v0160-zh.html) · 文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
