# Diting

**面向 AI Agent 的本地单二进制 Rust + V8 信息引擎，零 Chromium 平替 Firecrawl 与 Playwright。** 内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制/纯 Rust 加密栈。零 Chromium，零 Docker，零 Node.js。

Diting 面向需要看、读、找、操作和记住页面的 Agent，坚持本地/自托管单二进制路线，不另开托管浏览器云平台。

当前最新正式发布版本是 **[v0.18.0](https://github.com/yinnho/diting/releases/tag/v0.18.0)**（五平台预编译包含纯静态 `x86_64-unknown-linux-musl`、Homebrew `brew install yinnho/tap/diting`、Scoop `yinnho/scoop-bucket`、AUR `diting-bin`、官方 MCP Registry `io.github.yinnho/diting@0.18.0`）。

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-zh.png" width="760" alt="主流 Agent 浏览器引擎横向对比：Diting v0.18 对比 Crawl4AI、Lightpanda、Chrome/Playwright、Firecrawl 自托管与 Browser Use。">
</p>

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

## v0.18.0 核心亮点

- **真实每 iframe 独立 `v8::Context` 与 Waves A–P 十六轮单栈安全收敛**：淘汰 `with(__scope)` 提升，为每个 iframe 分配独立子 `v8::Context` Realm（独立全局/CSP 与关闭自动回收）；完成 16 轮安全、内存与单栈架构收敛（Fast API/V8 FFI/RefCell 借用门禁、CDP/iframe/Worker/SSRF 隔离、V8/ESM/Worker/HTTP/PDF/截图单栈归一、`GOD_FILE_GRANDFATHER` 与 `R1B_EXCEPTIONS` 双清零、Windows `current_rss_bytes`）。
- **真实生产 SPA 与微前端兼容突破（小红书 `ark` & X `x-web`）**：补齐 `iframe`/`DOMParser` `replaceChild` 与真实 `DocumentType`；清理 345 个 WebIDL 接口 / 1,939 个非构造原型方法的多余 `.prototype`（根治 Proxy 沙箱 `Illegal invocation`）；对齐 WAAPI `getComputedStyle().transform` `matrix(...)` 序列化、消除 `currentcolor` 栈溢出递归、补齐 `cubic-bezier` 二分求根（X `x-web` `x-client-transaction-id` 100% 字节对齐）；为无 parser `<script type="module">` 页面保留 `<link rel="modulepreload">` 预加载并按规范 UTF-8 解码；为交互会话挂载独立 8 MiB `HttpCache`。
- **静态 `x86_64-unknown-linux-musl` 与纯原生 V8 内核（`v0.17.0`–`v0.17.1`）**：新增零依赖静态 Linux x86_64 musl 发布包（兼容 CentOS 7 / Ubuntu 22.04 / Alpine）；纯 Rust 原生 `BinaryHeap` 事件循环/定时器内核；DOM1500 快 `6.56×`、`getComputedStyle` 快 `12.99×`、600 控件 `/state` 快 `5.15×`、3 真实 SPA CPU `-53.5%` / 墙钟 `-46.4%`；按 Tokio Runtime 隔离 HTTP/2 池、表单跳转 `/eval` 收敛、跨域 iframe SSO 修复及默认无限频自托管配置。
- **7.1–7.2 MB 冷启动物理内存与 `1→N` V8 池化（`v0.16.3` 实测基线）**：`11.8–11.9 MB` 冷启动 RSS，10 并发 V8 会话仅 `56.2–67.5 MB`（单会话 `+3.74–5.00 MB`），完整 3,077 节点 GitHub SPA `84.9 MB`、连续 4 个重型 SPA 关闭后平直回落 `23.6–25.0 MB`（详见 [基准数据](Benchmarks)）。
- **官方上游 WPT Tier-A 47 套件实测（`v0.16.0`，`@ 006e026e82`）**：单次无重试通过 **8,256 / 10,167（81.20%，较 v0.15.0 +897 题）**、子断言 **98.91%**，其中纯 Rust `WebCryptoAPI` **338 / 338（100%）**（[交互看板](https://diting.aginx.net/wpt.html) · [47 套件明细](Upstream-WPT-Tier-A-v0.16.0)）。明确说明：这是精选 47 套件核心子集，不是完整上游 WPT 全仓库。
- **Firecrawl v1/v2 平替、15 工具 `diting mcp` 与省 92.0% Token**：支持编号引用 Markdown（`format: "citations"`）、按标题 RAG `chunks`、HTML 表格 JSON、21 引擎中文优先元搜索与 0-Token Flow 重放。

工程深度复盘：[纯 Rust 拿下 100% WebCryptoAPI 与 4× DOM 变异热路径优化](https://diting.aginx.net/blog/v0160-zh.html) · 文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
