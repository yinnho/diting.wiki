# Built-in MCP Stdio & Native WebMCP

Diting ships **both** sides of the agent tool story inside the same zero-Chromium, zero-Node.js binary:

1. **Built-in 16-Tool MCP JSON-RPC 2.0 Stdio Server (`diting mcp`)** — connect Claude Code, Claude Desktop, Cursor, or Codex directly to Diting with zero Node.js required (published on the official MCP Registry as `io.github.yinnho/diting`).
2. **Native WebMCP (enabled by default)** — discover and invoke *page-defined* typed tools exposed directly by websites instead of burning context tokens on screenshots and raw DOM dumps.

## 1. Built-in 16-Tool MCP Stdio Server (`diting mcp`)

Configure your MCP client to spawn `diting mcp` directly:

```json
{
  "mcpServers": {
    "diting": {
      "command": "diting",
      "args": ["mcp"]
    }
  }
}
```

Included 16 tools cover page extraction (`diting_fetch` with `format: "citations"`, `chunks`, `tables`, `exclude_selectors`, `disable_css`, `wait_ms`), symlink-safe binary downloads (`diting_download`), 21-engine meta-search (`diting_search`), site URL discovery (`diting_map`), health (`diting_health`), stateful browser sessions (`create`, `navigate`, `snapshot`, `click`, `input`, `eval`, `verdict`, `close`), flow replay (`diting_flow_run`), and WebMCP tool discovery/invocation (`diting_webmcp_list`, `diting_webmcp_call`).

## 2. Three Native WebMCP Surfaces in Diting v0.18.4

1. **Declarative HTML forms (zero JS):** Any HTML `<form toolname="..." tooldescription="...">` with labeled inputs is automatically registered as a typed WebMCP tool (try it live on [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html), listed on [Awesome WebMCP Sites](https://github.com/LF3551/awesome-webmcp-sites)).
2. **Imperative JavaScript API:** Pages can register, update, and unregister tools dynamically via `document.modelContext` / `navigator.modelContext`.
3. **CDP `WebMCP` domain:** Agents and harnesses attached over CDP can list, inspect schemas for, and call page tools directly (**71 / 71 = 100%** at 60s cap; **69 / 71 = 97.18%** at 15s cap).

## Measured token reduction (reproducible demo)

In the included two-stage GPU procurement workflow (`examples/webmcp-demo/`), switching from traditional browser-driving loops to native WebMCP cuts round-trips, payload, and tokens sharply:

| Approach | Round-trips | Screenshots | Payload | LLM Context Tokens |
| --- | ---: | ---: | ---: | ---: |
| Traditional CDP / DOM + screenshot loop | 14 | 3 | 274 KB | 3,551 |
| **Diting Native WebMCP** | **3** | **0** | **1.8 KB** | **470 (-86.8%)** |

## Disabling WebMCP

If you want a page loaded with WebMCP APIs disabled:

```bash
diting --disable-webmcp
# or:
DITING_WEBMCP=0 diting
```

See also: [examples/webmcp-demo](https://github.com/yinnho/diting/tree/main/examples/webmcp-demo), [CDP and Playwright](CDP-and-Playwright), and [Benchmarks](Benchmarks).
