# HTTP API

HTTP is a primary protocol face. A local `diting` process serves plain JSON REST on `http://127.0.0.1:8089` (configurable via `DITING_BIND`).

| Intent | Route |
| --- | --- |
| Health & build commit | `GET /health` |
| Compiled capabilities | `GET /doctor` |
| Read one page (Markdown / citations / RAG chunks / JSON tables) | `POST /fetch` |
| 21-engine meta-search | `POST /search` |
| Run JavaScript once | `POST /eval` |
| Click one element | `POST /click` |
| CPU screenshot | `POST /screenshot` |
| Deterministic HTML → PDF / MP4 | `POST /pdf`, `POST /video` |
| Download a file | `POST /download` |
| Multi-step session lifecycle | `POST /session/create`, `GET /session/{id}/snapshot`, `POST /session/{id}/input`, `POST /session/{id}/click`, `POST /session/{id}/eval`, `GET /session/{id}/cookies`, `GET /session/{id}/network`, `DELETE /session/{id}` |
| Replay a recorded flow (0 tokens) | `POST /flow/run` |
| Drop-in Firecrawl v1/v2 API | `POST /v1/scrape`, `POST /v1/search`, `POST /v1/map` (plus `/v2/*` aliases) |

## Read a page (with token-saving citations, RAG chunks & JSON tables)

```bash
curl -sS -X POST http://127.0.0.1:8089/fetch \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","format":"citations","chunks":true,"tables":true,"exclude_selectors":["nav","footer"]}'
```

- `format: "citations"` (or `reference_links: true`) folds inline URLs into numbered `[text][1]` references + structured `references[]`.
- `chunks: true` (with optional `chunk_max_chars`) splits Markdown along heading hierarchy into RAG chunks.
- `tables: true` extracts HTML tables as structured JSON rows (deferred until post-SPA settle in `v0.18.4`).
- `disable_css: true` skips external stylesheet downloads while dispatching `load` events so CSS chunk promises never stall (`v0.18.3`).
- `wait_ms` waits for late SPA mutations after `domcontentloaded`/`load` (`v0.18.3`).
- `js_extract` runs an extraction expression inside the page's V8 context and returns structured JSON.

## Drop-in Firecrawl v1/v2 compatibility

Point existing Firecrawl SDK clients at `http://127.0.0.1:8089` by changing only `BASE_URL` — zero API keys, zero Chromium:

```bash
curl -sS -X POST http://127.0.0.1:8089/v1/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","formats":["citations","links"],"onlyMainContent":true}'

curl -sS -X POST http://127.0.0.1:8089/v1/map \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://diting.aginx.net","limit":20}'

curl -sS -X POST http://127.0.0.1:8089/v1/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"rust web engine","limit":5}'
```

## Stateful sessions

Use a session when a workflow spans multiple steps (login, SPA filters, multi-page forms, XHR capture):

1. `POST /session/create` with `{"url": "..."}` (optionally seeding `cookies`). Returns `session_id`.
2. `GET /session/{id}/snapshot` to inspect compact interactive element refs (`e1`, `e2`, ...).
3. `POST /session/{id}/input`, `POST /session/{id}/click`, or `POST /session/{id}/eval` to interact.
4. `GET /session/{id}/cookies` / `GET /session/{id}/network` to inspect cookies or captured XHR/Fetch calls.
5. `DELETE /session/{id}` (or `POST /session/{id}/close`) when done.

## Flows (0-token replay)

A flow is a JSON document of recorded session operations. Once an agent works out a multi-step workflow, it can be exported, edited, and replayed deterministically via `POST /flow/run` without spending LLM tokens.

Flows are private, user-owned assets; this wiki does not host a public marketplace of site-specific flows.

See also: [CDP and Playwright](CDP-and-Playwright), [WebMCP](WebMCP), and the complete route guide in [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md).
