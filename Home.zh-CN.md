# Diting

**面向 AI Agent 的单二进制信息引擎。** 一个 Rust 可执行文件，内置 V8（`rusty_v8`）以及自研 HTTP/TLS/CSS/布局/CPU 绘制栈。零 Chromium，零 Docker。

Diting 面向需要看、读、找、操作和记住页面的 Agent。它是本地、可自托管的引擎——不是像素级 Chrome 替代品，也不是托管浏览器云平台。

当前最新正式发布版本是 **[v0.15.0](https://github.com/yinnho/diting/releases/tag/v0.15.0)**（提供 macOS arm64/x86_64、Linux x86_64/arm64-musl、Windows x86_64 五平台预编译包）。

## 从这里开始

- [安装](Installation)
- [HTTP API](HTTP-API)
- [CDP 与 Playwright](CDP-and-Playwright)
- [WebMCP](WebMCP)
- [基准数据](Benchmarks)
- [官方上游 WPT Tier-A 47 套件实测（v0.15.0）](Upstream-WPT-Tier-A-v0.15.0)
- [图表与报告](Reports.zh-CN)
- [English home](Home)

## 协议面

HTTP 与 CDP 共用同一端口（`8089`），原生 WebMCP 默认开启。

- **HTTP。** 启动 `diting` 后直接通过普通 REST 调用 `http://127.0.0.1:8089`，任何语言或 Agent 工具均可直连。
- **CDP。** Playwright 可通过 `chromium.connectOverCDP("http://127.0.0.1:8089")` 直接接入（含 `browser.new_context()`），`v0.15.0` 可运行 CDP 冒烟测试 **62 / 62（100%）** 通过。
- **原生 WebMCP。** 支持命令式 `document.modelContext`、声明式 HTML `<form toolname="...">` 零 JS 表单工具与 CDP `WebMCP` 域（60s 档 **71 / 71**）。原生 WebMCP 本身不是 MCP server，仓库提供零依赖的 MCP JSON-RPC 2.0 stdio 桥接脚本（`examples/webmcp-demo/mcp_server.mjs`）。

## v0.15.0 核心亮点

- **多 Isolate 可抢占 Web Workers**：按需为每个 `new Worker(...)` 懒创建独立 OS 线程 + 快照恢复的 `v8::Isolate`，`terminate()` 可在 `<= 5 ms` 内抢占死循环；无 Worker 页面零额外线程（冷启动 `/health` RSS **23.38 MB**，空载 CPU **0.00%**）。
- **官方上游 WPT Tier-A 47 套件实测（`@ 006e026e82`）**：单次无重试通过 **7,359 / 10,167（72.38%）**、子断言 **1,429,688 / 1,462,366（97.77%）**（[47 套件明细看板](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md)）。明确说明：这是精选 47 套件子集，不是完整上游 WPT 全仓库。
- **Agent 上下文与能耗优势**：仓内可复现 10 项多步 Agent 任务 **10 / 10** 全过，比 CDP 截图+DOM 循环节省 **92.0%** LLM 上下文 Token（`1,517` vs `18,907`）；原生 WebMCP 示例减少 **86.8%** Token。
- **65 轮全引擎安全与健壮性加固**：覆盖 V8/WebIDL/DOM/CSS/布局/XPath 递归上限、OOM 炸弹防护、`v8::Private` 内部标志隔离、DNS 后 SSRF 校验及 CSP3/Trusted Types/同源隔离。
- **21 引擎原生聚合搜索（含中文互联网）、0-Token Flow 确定性回放、CPU 截图与文档/视频导出**（HTML 转 PDF/PPTX/DOCX/MP4）。

源码与接口文档见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md)、[SECURITY.md](https://github.com/yinnho/diting/blob/main/SECURITY.md)、[Discussions](https://github.com/yinnho/diting/discussions)。

Apache-2.0。
