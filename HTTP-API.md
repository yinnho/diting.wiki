# HTTP API

HTTP is a current protocol face. A local `diting` process serves plain REST. The examples use `http://127.0.0.1:8089`.

| Intent | Route |
| --- | --- |
| Health | `GET /health` |
| Compiled capabilities | `GET /doctor` |
| Read one page | `POST /fetch` |
| Search | `POST /search` |
| Run JavaScript once | `POST /eval` |
| Click one element | `POST /click` |
| Screenshot | `POST /screenshot` |
| Download a file | `POST /download` |
| Multi-step session | `POST /session/create`, then snapshot, click, input, close |
| Replay a recorded flow | `POST /flow/run` |
| Firecrawl-compatible scrape | `POST /v1/scrape` |

## Read a page

```bash
curl -sS -X POST http://127.0.0.1:8089/fetch \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","format":"markdown"}'
```

For a page that renders with JavaScript, `js_extract` can pull structured data from the page.

## Sessions

Use a session when the task has several steps, such as a login or a form.

1. `POST /session/create` with the start URL. The response includes `session_id`.
2. `GET /session/{id}/snapshot` to get element refs such as `e1`.
3. `POST /session/{id}/input` and `POST /session/{id}/click` using those refs.
4. `POST /session/{id}/close` when finished.

Cookies can be injected when a session is created, and exported later.

## Flows

A flow is a JSON document of session steps. After an agent has worked out a path, that path can be exported, edited, and replayed with `POST /flow/run`. Replay does not spend model tokens.

Flows are private assets of the person or organization that recorded them. This wiki does not list site-specific flows.

The full route guide is [SKILL.md](https://github.com/yinnho/diting/blob/main/SKILL.md).
