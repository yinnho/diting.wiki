# Diting

**面向 AI Agent 的本地单二进制 Rust + V8 信息引擎，零 Chromium 平替 Firecrawl 与 Playwright。** 内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制/纯 Rust 加密栈。零 Chromium，零 Docker，零 Node.js。

Diting 面向需要看、读、找、操作和记住页面的 Agent，坚持本地/自托管单二进制路线，不另开托管浏览器云平台。

当前最新正式发布版本是 **[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)**（Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158；五平台预编译包含纯静态 `x86_64-unknown-linux-musl`、Homebrew `brew install yinnho/tap/diting`、Scoop `yinnho/scoop-bucket`、AUR `diting-bin`、官方 MCP Registry `io.github.yinnho/diting@0.19.0`）。

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-zh.png" width="760" alt="主流 Agent 浏览器引擎横向对比：Diting v0.18 对比 Crawl4AI、Lightpanda、Chrome/Playwright、Firecrawl 自托管与 Browser Use。">
</p>


[![Diting v0.19.0 — 103 毫秒发布片（Rust 1.101.0 + V8 15.8 / Chrome 158，零 Chromium）](https://diting.aginx.net/videos/v0190-film-b-103ms.gif)](https://diting.aginx.net/videos/diting-v0190-film-b-103-milliseconds-en.mp4)

*v0.19.0 发布片：[**103 Milliseconds (28s)**](https://diting.aginx.net/videos/diting-v0190-film-b-103-milliseconds-en.mp4) · [Inside One Binary (32s)](https://diting.aginx.net/videos/diting-v0190-film-a-inside-one-binary-en.mp4) · [10 Agents, 56 MB (34s)](https://diting.aginx.net/videos/diting-v0190-film-c-10-agents-56mb-en.mp4)*

## 从这里开始

- [安装](Installation)
- [HTTP API 与 Firecrawl v1/v2](HTTP-API)
- [CDP 与 Playwright](CDP-and-Playwright)
- [WebMCP 与内置 MCP Stdio](WebMCP)
- [基准数据](Benchmarks)
- [官方上游 WPT Tier-A 47 套件实测（v0.19.0）](Upstream-WPT-Tier-A-v0.19.0)
- [图表与报告](Reports.zh-CN)
- [English home](Home)

## 协议面

HTTP、Firecrawl v1/v2、CDP 与原生 WebMCP 共用同一 `:8089` 端口，同一二进制还可直接以 `diting mcp` 启动内置 16 工具 MCP 服务：

- **HTTP 与 Firecrawl v1/v2。** 启动 `diting` 后即可调用普通 REST（`/fetch`、`/search`、`/session/*`、`/flow/run`）或兼容 Firecrawl 的 `/v1/scrape`、`/v1/search`、`/v1/map`（含 `/v2/*` 别名）。
- **内置 16 工具 MCP Stdio（`diting mcp`）。** 零 Node.js 启动标准 JSON-RPC 2.0 MCP 服务，开箱提供 `diting_fetch`（编号引用/RAG 分块/表格 JSON/`disable_css`/`wait_ms`）、`diting_download`（防符号链接二进制下载）、`diting_search`、`diting_map`、会话交互与 WebMCP。
- **CDP。** Playwright 可通过 `chromium.connectOverCDP("http://127.0.0.1:8089")` 直接接入（含 `browser.new_context()`），可运行 CDP 冒烟测试 **62 / 62（100%）** 通过。
- **原生 WebMCP（默认开启）。** 支持命令式 `document.modelContext`、声明式 HTML `<form toolname="...">` 零 JS 表单工具与 CDP `WebMCP` 域（60s 档 **71 / 71**）。

## v0.18.4 – v0.19.0 核心亮点

- **第三方独立评测 [WebStone](https://webstone.lexmount.io/?track=webfetch) 官方双榜第 1（维护者基于 `v0.18.2` 实测）**：**WebMainBench（545 页冻存 HTML）全部 6 款浏览器第 1 名**，综合 **67.53**（超 Moli `55.53` +12.00 分、超 Chromium 156 `49.86` +17.67 分、超 Lightpanda `47.27` +20.26 分；公式 `86.70`，p50 `103 ms` 比 Moli 快 4.4×、比 Chromium 快 14.2×，[`webstone-site#56`](https://github.com/lexmount/webstone-site/pull/56#issuecomment-7979093738)）；**LexBench Web Fetch（532 题在线）全部 6 个本地配置第 1 名**，Full content **69.2%** / Main content **83.3%**（[`webstone#515`](https://github.com/lexmount/webstone/pull/515)）。
- **Rust 1.101.0 + Edition 2024 + V8 15.8（Chrome 158）与 5.25× SPA 提速（`v0.19.0`）**：全仓 15 个自研 crate 升级至 **Rust 1.101.0** / **Edition 2024** / Cargo `resolver = "3"` 并开启零路径泄露 `trim-paths = "object"` 发布构建，嵌入式 JS 引擎直升 **`rusty_v8 158.1.0`**（**V8 `15.8.62.23`**）；实测 **Tailwind 4K** `570.6 ms → 108.7 ms`（**5.25×**）、**`dispatchEvent` 5K** `192.63 ms → 19.25 ms`（**10.0×**）、**`getComputedStyle` 1500** `39.75 ms → 15.75 ms`（**2.52×**）、**Reflow 5×** `108.4 ms → 67.5 ms`（**-37.7%**），冷启动 `77.0 ms`、视口 PNG 截图 `11.3 ms`。
- **官方上游 WPT Tier-A 47 套件冲破 `92.40%`（`v0.19.0`，`@ 006e026e82`）**：单次无重试实测 **9,394 / 10,167（92.40%，较 `v0.18.4` +445 题且全 47 套件零回归、较基线 +4,932 题）**、子断言 **99.43%**，全量耗时从 `18m38s` 再压至 **14m33s（-21.9%）**；**11 套件 100% 满分**（新增 `workers` 236/236 与 `cors` 25/25，含 `WebCryptoAPI` 338/338 与 `url` 79/79）、**36 套件 ≥ 90%**、**41 套件 ≥ 80%**，不含 `encoding` 的 46 套件首次跨过 **91.36%**（[交互看板](https://diting.aginx.net/wpt.html) · [47 套件明细](Upstream-WPT-Tier-A-v0.19.0) · [`wptreport.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz)）。明确说明：这是精选 47 套件核心子集，不是完整上游 WPT 全仓库。
- **四重 Realm 隔离世界对齐、Playwright 非阻塞点击/文件选择器与 `diting setup`（`v0.18.5`–`v0.19.0`）**：收口主世界 / CDP 隔离世界 / 子 `<iframe>` / Worker 膜不变量并加入 `scripts/gate_realm.py` CI 门禁；补齐原生 `diting#g:fcQueue` 文件选择器抽取、`<input type="file">` 点击激活、有界解析器媒体加载及 25ms 延迟链接导航窗口（点击后 `CallOn`/`ReleaseObject`/`Page.enable` 不再被慢速导航阻塞，WebStone Headless L2 **181/181**、L1 `raw_cdp` **374/375**、Playwright **133/133**）；新增 `diting setup <客户端>` 一条命令自动写入 7 大 MCP 客户端配置。
- **Round 3 全仓安全、隔离与质量加固（Waves Q–T 50/50 项清零，`v0.18.4`）**：清零全部 11 项 P0（`NodeList` 独占 InternalField、`v8::Private` `swCspMeta`/`BroadcastChannel`、3 条 iframe 沙箱逃逸、安全 HTTP/1.1 解析器、`foreground::drain` 看门狗与 UTF-8/递归护栏）、24 项 P1（私有 CSP、ESM 每跳 CORS/CSP、fail-closed SSRF、Observer 复用、单栈归一）与 15 项 P2（防符号链接 `diting_download`、SVG/`data:` `<img>` 光栅化、10 热点大文件拆分、默认特性 CI 矩阵）。
- **大型 ES Module 图、`disable_css`/`wait_ms`、多会话隔离与百倍 CSSOM 变量（`v0.18.2`–`v0.18.3`）**：ES Module 并发上限 `64 → 1024`（24 并发信号量）、跨域 CDN `Origin` CORS 与 `<link rel="modulepreload">` 修复；`/fetch` 与 `diting_fetch` 支持 `disable_css`/`wait_ms`（LexBench Web Fetch 超时降 67%）；按 DOM 纪元缓存 `:root` 自定义属性枚举（提速 104×–125×）；根治 `SharedIsolate` 跨上下文微任务与 `foreground::drain` 泄漏；`flow http` 接入 `diting_net::hedge` 代理容灾。
- **真实每 iframe 独立 `v8::Context`、静态 `x86_64-linux-musl` 与纯原生 V8 内核（`v0.17.0`–`v0.18.0`）**：每 iframe 独立 `v8::Context` Realm；16 轮单栈安全收敛；零依赖纯静态 Linux x86_64 musl；原生 Rust `BinaryHeap` 事件循环；DOM1500 快 `6.56×`、`getComputedStyle` 快 `12.99×`、3 真实 SPA CPU `-53.5%` / 墙钟 `-46.4%`。
- **7.1–7.2 MB 冷启动物理内存与 `1→N` V8 池化（`v0.16.3` 实测基线）**：`11.8–11.9 MB` 冷启动 RSS，10 并发 V8 会话仅 `56.2–67.5 MB`（单会话 `+3.74–5.00 MB`），完整 3,077 节点 GitHub SPA `84.9 MB`、连续 4 个重型 SPA 关闭后平直回落 `23.6–25.0 MB`（详见 [基准数据](Benchmarks)）。
- **Firecrawl v1/v2 平替、16 工具 `diting mcp` 与省 92.0% Token**：支持编号引用 Markdown（`format: "citations"`）、按标题 RAG `chunks`、HTML 表格 JSON、21 引擎中文优先元搜索与 0-Token Flow 重放。

工程深度复盘：[零 Chromium、7.1 MB 的 Rust + V8 引擎拿下 47 套件官方 WPT 88.02%（`v0.18.4`）](https://diting.aginx.net/blog/v0184-zh.html) · [纯 Rust 拿下 100% WebCryptoAPI（`v0.16.0`）](https://diting.aginx.net/blog/v0160-zh.html) · 文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
