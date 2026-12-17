> **Superseded by [Upstream WPT Tier-A (v0.16.0)](Upstream-WPT-Tier-A-v0.16.0)** (`8,256 / 10,167 = 81.20%`, `WebCryptoAPI 338/338 = 100.0%`). Kept below as historical archive.

# Upstream WPT Tier-A 47-Suite Report (`v0.15.0`)

![Diting v0.15.0 official upstream WPT Tier-A 47-suite progression from 43.97% to 72.38%](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution-en.png)

> **Scope notice:** This benchmark measures **47 curated Tier-A core web-platform suites** from official upstream `web-platform-tests` (`@ 006e026e82`, `10,167` executable testharness cases; `1,757` non-testharness files excluded). It is a broad core-platform subset, **not** the full multi-ten-thousand-file upstream WPT repository.

## Headline single-run numbers (`v0.15.0`, commit `4d279c2f`)

- **All 47 suites:** **7,359 / 10,167 cases (72.38%)**, **1,429,688 / 1,462,366 subtests (97.77%)** — **+2,897 cases** from the initial 43.97% baseline (wall time `35m29s`, zero retries).
- **Non-`encoding` 46 suites:** **6,079 / 8,855 cases (68.65%)**, **279,465 / 311,961 subtests (89.58%)**.
- **Full 47-suite breakdown (live table):** [`tools/diting-wpt-runner/SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md)

## Suite tier highlights

- **5 suites at 100.0% cases & subtests:** `html/webappapis/atob` (`2/2`), `structured-clone` (`3/3`), `timers` (`27/27`), `urlpattern` (`10/10`), `user-timing` (`59/59`).
- **11 suites >= 90%:** plus `eventsource` (`98.1%`), `encoding` (`97.6%`), `domxpath` (`96.6%`), `compression` (`94.7%`), `webmessaging` (`90.5%`), `webmcp` (`90.4%`).
- **19 suites >= 80%:** plus `xhr` (`89.7%`), `IndexedDB` (`89.0%`), `workers` (`86.0%`), `hr-time` (`85.7%`), `FileAPI` (`85.3%`), `cors` (`84.0%`), `webstorage` (`82.5%`), `fetch/data-urls` (`80.0%`).
- **Major `v0.15.0` climbs:** `content-security-policy` (`623/951 = 65.5%`, `+84` files in a single commit after routing CSP worker/worklet fetches through the shared `HttpClient`), `trusted-types` (`153/240 = 63.7%`), `css/selectors` (`224/298 = 75.2%`), `fetch/api` (`259/333 = 77.8%`), `dom` (`576/821 = 70.2%`), `streams` (`107/157 = 68.2%`), `html/semantics/forms` (`337/520 = 64.8%`), `css/css-properties-values-api` (`70/107 = 65.4%`), `css/cssom` (`172/269 = 63.9%`).

## Honest caveats

The remaining ~2,808 failures in this 47-suite pack are concentrated in newer draft specs, HTTP/2 WebSockets, and long-tail CSSOM / Reporting API / HTML parser edge cases.

## How to reproduce locally

`tools/diting-wpt-runner` boots unmodified official Python `wptserve` with zero `/etc/hosts` edits:

```bash
cargo build --release -p diting-browser --features stealth,screenshot
cargo build --release --manifest-path tools/diting-wpt-runner/Cargo.toml

# Run any Tier-A suite (or all 47 suites listed in SCORECARD.md)
./tools/diting-wpt-runner/target/release/diting-wpt-runner \
  --upstream-wpt /path/to/wpt \
  --diting-bin ./target/release/diting \
  --suite dom
```

See [`tools/diting-wpt-runner/README.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/README.md) and [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md) for the exact commit hash and full 47-suite list.
