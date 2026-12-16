# Native WebMCP

Diting enables **native WebMCP** by default so AI agents can invoke typed tools exposed directly by web pages instead of burning context tokens on screenshots and raw DOM dumps.

> **Important distinction:** Native WebMCP lets the Diting engine discover and invoke *page-defined* tools. Diting itself is not a standalone MCP server, though the repository includes a zero-dependency MCP JSON-RPC 2.0 stdio bridge (`examples/webmcp-demo/mcp_server.mjs`) that connects page WebMCP tools to any MCP client (Claude Code, Codex, Cursor, etc.).

## Three WebMCP surfaces in Diting v0.15.0

1. **Declarative HTML forms (zero JS):** Any HTML `<form toolname="..." tooldescription="...">` with labeled inputs is automatically registered as a typed WebMCP tool.
2. **Imperative JavaScript API:** Pages can register, update, and unregister tools dynamically via `document.modelContext` / `navigator.modelContext`.
3. **CDP `WebMCP` domain:** Agents and harnesses attached over CDP can list, inspect schemas for, and call page tools directly (**71 / 71 = 100%** at 60s cap; **69 / 71 = 97.18%** at 15s cap).

## Measured token reduction (reproducible demo)

In the included two-stage GPU procurement workflow (`examples/webmcp-demo/`), switching from traditional browser-driving loops to native WebMCP cuts round-trips, payload, and tokens sharply:

| Approach | Round-trips | Screenshots | Payload | LLM Context Tokens |
| --- | ---: | ---: | ---: | ---: |
| Traditional CDP / DOM + screenshot loop | 14 | 3 | 274 KB | 3,551 |
| **Diting Native WebMCP** | **3** | **0** | **1.8 KB** | **470 (-86.8%)** |

## Bridging WebMCP into any MCP client

Start `diting` locally, then point your MCP client at the included stdio bridge:

```bash
DITING_BIND=127.0.0.1:8089 diting
node examples/webmcp-demo/mcp_server.mjs
```

## Disabling WebMCP

If you want a page loaded with WebMCP APIs disabled:

```bash
diting --disable-webmcp
# or:
DITING_WEBMCP=0 diting
```

See also: [examples/webmcp-demo](https://github.com/yinnho/diting/tree/main/examples/webmcp-demo), [CDP and Playwright](CDP-and-Playwright), and [Benchmarks](Benchmarks).
