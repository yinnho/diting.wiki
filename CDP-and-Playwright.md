# CDP and Playwright

CDP (Chrome DevTools Protocol) is a primary protocol face served on the same port (`8089`) as the HTTP REST API — no Chromium download required.

## Attaching Playwright

```js
import { chromium } from "playwright";

const browser = await chromium.connectOverCDP("http://127.0.0.1:8089");
const context = await browser.newContext();
const page = await context.newPage();
await page.goto("https://example.com");
console.log(await page.evaluate(() => document.body.innerText));
await page.screenshot({ path: "page.png" });
await context.close();
await browser.close();
```

## What works in v0.15.0

- **Playwright `browser.newContext()` / `browser.new_context()`** works directly over `connectOverCDP` alongside reusing `browser.contexts()[0]`.
- **`locator.click()`, `locator.fill()`, and `page.setContent()`**, including scrolling off-screen targets into view.
- **Multi-client CDP connections:** multiple CDP clients can attach concurrently; closing a client tears down the targets created by that client.
- **Multi-Isolate CDP support:** `Runtime.terminateExecution` and `Tracing` V8 CPU profiler work across dedicated-thread Web Worker Isolates.
- **CDP smoke coverage (`final12_cdp_smoke_65`):** **62 / 62 (100.0%)** runnable engine groups pass with zero panics (`6` core groups `269 / 269`).
- **Native WebMCP CDP domain:** enabled by default (`71 / 71` at 60s cap; disable with `--disable-webmcp` or `DITING_WEBMCP=0`). See [WebMCP](WebMCP).

## Version & user-agent reporting

- `/json/version` honestly reports `diting/<version>` in `Browser` (for example `diting/0.15.0`), rather than spoofing `"Chrome"`.
- The HTTP/page `User-Agent` uses a standard Chrome string so normal web sites render without mobile/unsupported-browser fallbacks.

See [README.md](https://github.com/yinnho/diting/blob/main/README.md) and [Benchmarks](Benchmarks) for full CDP and Lexbench notes.
