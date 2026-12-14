# Diting

**The information engine built for agents.** One Rust binary, its own V8, and its own HTTP/CSS/layout/paint stack. No Chromium.

Diting is for agents that need to see, read, find, act, and remember a page. It is a local, self-hosted engine. It is not a drop-in replacement for Chrome, and it is not a hosted browser platform.

The latest published release is [v0.14.0](https://github.com/yinnho/diting/releases/tag/v0.14.0). The one-line installer installs that latest published release. The workspace on `main` is at `0.15.0`, which is not yet a published release.

## Start here

- [Installation](Installation)
- [HTTP API](HTTP-API)
- [CDP and Playwright](CDP-and-Playwright)
- [Benchmarks](Benchmarks)
- [Reports](Reports)
- [中文首页](Home.zh-CN)

## Protocol faces

HTTP and CDP are current protocol faces, and native WebMCP is enabled by default.

- **HTTP.** Start `diting` and call plain REST on port 8089. Any HTTP client can use it.
- **CDP.** Playwright can attach with `chromium.connectOverCDP("http://127.0.0.1:8089")`.
- **Native WebMCP.** Page tools can be discovered and invoked in the engine. This is not a native MCP server. The repository includes an example bridge that exposes page WebMCP tools over MCP JSON-RPC stdio.

## What it does

- Read a page as markdown, including pages that need JavaScript.
- Search across native engines, including Chinese-web engines, and merge the results.
- Keep a stateful session for login and multi-step interaction.
- Replay a recorded flow with no model tokens.
- Take screenshots with the built-in renderer.
- Export documents and video from authored pages.

Source and route details: [README](https://github.com/yinnho/diting/blob/main/README.md), [agent guide](https://github.com/yinnho/diting/blob/main/SKILL.md), [discussion: What Diting is](https://github.com/yinnho/diting/discussions/99).

Apache-2.0.
