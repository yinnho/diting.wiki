# Diting

**给 agent 用的信息引擎。** 一个 Rust 二进制，自带 V8，以及自己的 HTTP/CSS/layout/paint。不依赖 Chromium。

Diting 面向需要看、读、找、操作和记住页面的 agent。它是本地、可自托管的引擎，不是 Chrome 的替代品，也不是托管浏览器平台。

当前最新正式发布版本是 [v0.14.0](https://github.com/yinnho/diting/releases/tag/v0.14.0)。一行安装器安装的是最新正式发布版本。`main` 上的工作区版本是 `0.15.0`，尚未正式发布。

## 从这里开始

- [安装](Installation)
- [HTTP API](HTTP-API)
- [CDP 与 Playwright](CDP-and-Playwright)
- [基准](Benchmarks)
- [报告](Reports.zh-CN)
- [English home](Home)

## 协议面

HTTP 和 CDP 是当前的协议面，原生 WebMCP 默认开启。

- **HTTP。** 启动 `diting` 后，用普通 REST 访问 8089 端口。任何 HTTP 客户端都可以调用。
- **CDP。** Playwright 可以用 `chromium.connectOverCDP("http://127.0.0.1:8089")` 接入。
- **原生 WebMCP。** 引擎可以发现并调用页面上的工具。这不是原生 MCP server。仓库里有一个示例桥，把页面的 WebMCP 工具接到 MCP JSON-RPC stdio。

## 它能做什么

- 把页面读成 markdown，包括需要 JavaScript 的页面。
- 聚合多个原生搜索引擎，其中包括中文网页搜索，并合并结果。
- 用有状态会话处理登录和多步操作。
- 回放已经录好的 flow，不再消耗模型 token。
- 用内置渲染器截图。
- 从编写的页面导出文档和视频。

源码和路由说明见 [README.zh-CN](https://github.com/yinnho/diting/blob/main/README.zh-CN.md)、[agent 指南](https://github.com/yinnho/diting/blob/main/SKILL.md)、[讨论：What Diting is](https://github.com/yinnho/diting/discussions/99)。

Apache-2.0。
