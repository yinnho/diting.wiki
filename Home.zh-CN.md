# Diting

**面向 AI Agent 的本地单二进制 Rust + V8 信息引擎，零 Chromium 平替 Firecrawl 与 Playwright。** 内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制/纯 Rust 加密栈。零 Chromium，零 Docker，零 Node.js。

Diting 面向需要看、读、找、操作和记住页面的 Agent，坚持本地/自托管单二进制路线，不另开托管浏览器云平台。

当前最新正式发布版本是 **[v0.18.4](https://github.com/yinnho/diting/releases/tag/v0.18.4)**（五平台预编译包含纯静态 `x86_64-unknown-linux-musl`、Homebrew `brew install yinnho/tap/diting`、Scoop `yinnho/scoop-bucket`、AUR `diting-bin`、官方 MCP Registry `io.github.yinnho/diting@0.18.4`）。

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-zh.png" width="760" alt="主流 Agent 浏览器引擎横向对比：Diting v0.18 对比 Crawl4AI、Lightpanda、Chrome/Playwright、Firecrawl 自托管与 Browser Use。">
</p>

## 从这里开始

- [安装](Installation)
- [HTTP API 与 Firecrawl v1/v2](HTTP-API)
- [CDP 与 Playwright](CDP-and-Playwright)
- [WebMCP 与内置 MCP Stdio](WebMCP)
- [基准数据](Benchmarks)
- [官方上游 WPT Tier-A 47 套件实测（v0.18.4）](Upstream-WPT-Tier-A-v0.18.4)
- [图表与报告](Reports.zh-CN)
- [English home](Home)

## 协议面

HTTP、Firecrawl v1/v2、CDP 与原生 WebMCP 共用同一 `:8089` 端口，同一二进制还可直接以 `diting mcp` 启动内置 16 工具 MCP 服务：

- **HTTP 与 Firecrawl v1/v2。** 启动 `diting` 后即可调用普通 REST（`/fetch`、`/search`、`/session/*`、`/flow/run`）或兼容 Firecrawl 的 `/v1/scrape`、`/v1/search`、`/v1/map`（含 `/v2/*` 别名）。
- **内置 16 工具 MCP Stdio（`diting mcp`）。** 零 Node.js 启动标准 JSON-RPC 2.0 MCP 服务，开箱提供 `diting_fetch`（编号引用/RAG 分块/表格 JSON/`disable_css`/`wait_ms`）、`diting_download`（防符号链接二进制下载）、`diting_search`、`diting_map`、会话交互与 WebMCP。
- **CDP。** Playwright 可通过 `chromium.connectOverCDP("http://127.0.0.1:8089")` 直接接入（含 `browser.new_context()`），可运行 CDP 冒烟测试 **62 / 62（100%）** 通过。
- **原生 WebMCP（默认开启）。** 支持命令式 `document.modelContext`、声明式 HTML `<form toolname="...">` 零 JS 表单工具与 CDP `WebMCP` 域（60s 档 **71 / 71**）。

## v0.18.1 – v0.18.4 核心亮点

- **官方上游 WPT Tier-A 47 套件突破 `88.02%`（`v0.18.4`，`@ 006e026e82`）**：单次无重试实测 **8,949 / 10,167（88.02%，较 `v0.18.1` +486 题、较 `v0.16.0` +693 题、较基线 +4,487 题）**、子断言 **99.33%**，全量耗时从 `23m12s` 压至 **18m38s（-19.7%）**；**9 套件 100% 满分**（含纯 Rust `WebCryptoAPI` 338/338 与 **`url` 79/79**）、**29 套件 ≥ 90%**、**37 套件 ≥ 80%**，不含 `encoding` 的 46 套件达 **86.35%**（[交互看板](https://diting.aginx.net/wpt.html) · [47 套件明细](Upstream-WPT-Tier-A-v0.18.4)）。明确说明：这是精选 47 套件核心子集，不是完整上游 WPT 全仓库。
- **Round 3 全仓安全、隔离与质量加固（Waves Q–T 50/50 项清零，`v0.18.4`）**：清零全部 11 项 P0（`NodeList` 独占 InternalField、`v8::Private` `swCspMeta`/`BroadcastChannel`、3 条 iframe 沙箱逃逸、安全 HTTP/1.1 解析器、`foreground::drain` 看门狗与 UTF-8/递归护栏）、24 项 P1（私有 CSP、ESM 每跳 CORS/CSP、fail-closed SSRF、Observer 复用、单栈归一）与 15 项 P2（防符号链接 `diting_download`、SVG/`data:` `<img>` 光栅化、10 热点大文件拆分、默认特性 CI 矩阵）。
- **大型 ES Module 图、`disable_css`/`wait_ms`、多会话隔离与百倍 CSSOM 变量（`v0.18.2`–`v0.18.3`）**：ES Module 并发上限 `64 → 1024`（24 并发信号量）、跨域 CDN `Origin` CORS 与 `<link rel="modulepreload">` 修复；`/fetch` 与 `diting_fetch` 支持 `disable_css`/`wait_ms`（LexBench Web Fetch 超时降 67%）；按 DOM 纪元缓存 `:root` 自定义属性枚举（提速 104×–125×）；根治 `SharedIsolate` 跨上下文微任务与 `foreground::drain` 泄漏；`flow http` 接入 `diting_net::hedge` 代理容灾。
- **真实每 iframe 独立 `v8::Context`、静态 `x86_64-linux-musl` 与纯原生 V8 内核（`v0.17.0`–`v0.18.0`）**：每 iframe 独立 `v8::Context` Realm；16 轮单栈安全收敛；零依赖纯静态 Linux x86_64 musl；原生 Rust `BinaryHeap` 事件循环；DOM1500 快 `6.56×`、`getComputedStyle` 快 `12.99×`、3 真实 SPA CPU `-53.5%` / 墙钟 `-46.4%`。
- **7.1–7.2 MB 冷启动物理内存与 `1→N` V8 池化（`v0.16.3` 实测基线）**：`11.8–11.9 MB` 冷启动 RSS，10 并发 V8 会话仅 `56.2–67.5 MB`（单会话 `+3.74–5.00 MB`），完整 3,077 节点 GitHub SPA `84.9 MB`、连续 4 个重型 SPA 关闭后平直回落 `23.6–25.0 MB`（详见 [基准数据](Benchmarks)）。
- **Firecrawl v1/v2 平替、16 工具 `diting mcp` 与省 92.0% Token**：支持编号引用 Markdown（`format: "citations"`）、按标题 RAG `chunks`、HTML 表格 JSON、21 引擎中文优先元搜索与 0-Token Flow 重放。

工程深度复盘：[零 Chromium、7.1 MB 的 Rust + V8 引擎拿下 47 套件官方 WPT 88.02%（`v0.18.4`）](https://diting.aginx.net/blog/v0184-zh.html) · [纯 Rust 拿下 100% WebCryptoAPI（`v0.16.0`）](https://diting.aginx.net/blog/v0160-zh.html) · 文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
