# CDP and Playwright

CDP is a current protocol face, on the same port as the HTTP API.

Playwright can attach to a running `diting`:

```js
import { chromium } from "playwright";

const browser = await chromium.connectOverCDP("http://127.0.0.1:8089");
const context = browser.contexts()[0] ?? await browser.newContext();
const page = context.pages()[0] ?? await context.newPage();
await page.goto("https://example.com");
console.log(await page.evaluate(() => document.body.innerText));
await page.screenshot({ path: "page.png" });
await browser.close();
```

This path also covers `locator.click()`, `locator.fill()`, and `page.setContent()`. An off-screen target is scrolled into view. Several CDP clients can connect at once. Closing a connection closes the pages that connection opened.

`/json/version` reports `diting`. The page user agent stays Chrome.

Native WebMCP is enabled by default. It can be turned off with `--disable-webmcp` or `DITING_WEBMCP=0`. Native WebMCP is not a native MCP server.

See the [README](https://github.com/yinnho/diting/blob/main/README.md) for the current CDP notes.
