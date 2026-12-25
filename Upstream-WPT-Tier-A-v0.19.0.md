# Upstream WPT Tier-A 47-Suite Report (`v0.19.0`)

![Diting v0.19.0 official upstream WPT Tier-A 47-suite progression from 43.97% to 92.40%](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution-en.png)

![Zero Chromium: +445 more WPT tests passed in Diting v0.19.0](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig14-wpt-v0190-gains-en.png)

> **Scope disclosure:** This report measures **47 curated Tier-A core web-platform suites (`10,167` executable testharness cases from unmodified upstream `web-platform-tests/wpt @ 006e026e82`, with `1,757` non-testharness files excluded: 801 reftests, 273 crashtests, 485 print/ref, 81 manual/visual, 117 non-testharness)**. It is **not** the full multi-ten-thousand-file upstream WPT repository, and it shows Diting's own single-run verification rather than a competitor ranking. Interactive filterable version: [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html) · Standard `wpt.fyi` raw report: [`wptreport-v0.19.0-tier-a-47-suites.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz) (11 MB gzipped, SHA-256 `f1182e9dcb4cb76b1135898e1dc06e0b5d4855da2d31880d3390afdcec7dadb5`).

## Headline single-run numbers (`v0.19.0`, measured on `fbcd5f12`, Rust 1.101.0 + V8 15.8, verified 2026-12-25)

- **All 47 suites:** **9,394 / 10,167 cases (92.40%)**, **1,462,750 / 1,471,188 subtests (99.43%)** — **+4,932 cases** vs. initial 43.97% baseline, **+445 cases (+4.38 pp, 0 regressions)** vs. `v0.18.4` (`88.02%`), **+931 cases** vs. `v0.18.1`, and **+1,138 cases** vs. `v0.16.0` (single unadjusted run, **14m33s / 872.79s** wall time, **-21.9% faster** than `v0.18.4`'s `18m38s` and **-37.3% faster** than `v0.18.1`'s `23m12s`; 0 retries, 0 skipped, 0 custom exclusions).
- **Non-`encoding` 46 suites:** **8,090 / 8,855 cases (91.36%, +5.01 pp vs. `v0.18.4`)**, **311,140 / 319,371 subtests (97.42%)**.
- **11 suites at 100.0% cases & 100.0% subtests:** `WebCryptoAPI` (**338 / 338 · 70,992 / 70,992 subtests**), **`workers` (236 / 236, new!)**, `url` (79/79), `user-timing` (59/59), `compression` (38/38), `html/webappapis/timers` (27/27), **`cors` (25 / 25, +3 new!)**, `urlpattern` (10/10), `fetch/data-urls` (5/5), `html/webappapis/structured-clone` (3/3), `html/webappapis/atob` (2/2).
- **36 suites >= 90%** (up from 29 in `v0.18.4`) · **41 suites >= 80%** (up from 37) · **23 suites gained vs. `v0.18.4`, 0 regressed**.

## Top 12 suite breakthroughs (`v0.18.4` -> `v0.19.0`)

| Suite | `v0.18.4` | `v0.19.0` | Delta | Pass Rate |
| --- | ---: | ---: | ---: | ---: |
| `html/semantics/scripting-1` | 468 / 611 | **531 / 611** | **+63** | **86.9%** |
| `content-security-policy` | 855 / 951 | **915 / 951** | **+60** | **96.2%** |
| `html/semantics/forms` | 372 / 520 | **430 / 520** | **+58** | **82.7%** |
| `dom` | 682 / 821 | **727 / 821** | **+45** | **88.5%** |
| `css/selectors` | 263 / 298 | **291 / 298** | **+28** | **97.7%** |
| `css/cssom-view` | 198 / 234 | **225 / 234** | **+27** | **96.2%** |
| `html/semantics/interactive-elements` | 59 / 104 | **84 / 104** | **+25** | **80.8%** |
| `IndexedDB` | 433 / 462 | **456 / 462** | **+23** | **98.7%** |
| `css/cssom` | 247 / 269 | **267 / 269** | **+20** | **99.3%** |
| `webmcp` | 67 / 83 | **82 / 83** | **+15** | **98.8%** |
| `streams` | 142 / 157 | **156 / 157** | **+14** | **99.4%** |
| `selection` | 121 / 146 | **133 / 146** | **+12** | **91.1%** |

Additional gains: `fetch/api` +11 (`320/333`, 96.1%), `websockets` +11 (`578/751`, 77.0%), `intersection-observer` +8 (`156/164`, 95.1%), `html/dom` +8 (`160/258`, 62.0%), `domparsing` +4 (`61/97`, 62.9%), `hr-time` +4 (`19/21`, 90.5%), `cors` +3 (`25/25`, 100.0%), `xhr` +3 (`440/445`, 98.9%), `workers` +1 (`236/236`, 100.0%), `encoding` +1 (`1304/1312`, 99.4%), `resource-timing` +1 (`152/167`, 91.0%).

## Complete 47-suite visual scorecard

![Complete 47-Suite Upstream WPT Scorecard for Diting v0.19.0](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig13-wpt-47-suites-scorecard-en.png)

Full suite-by-suite table: [`tools/diting-wpt-runner/SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md) · Interactive version: [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).

## Reproduce locally

```bash
cargo build --release -p diting-browser --features stealth,screenshot
cargo build --release --manifest-path tools/diting-wpt-runner/Cargo.toml
./tools/diting-wpt-runner/checkout_upstream_wpt.sh /tmp/wpt_upstream
DITING_NO_PLUGINS=1 tools/diting-wpt-runner/target/release/diting-wpt-runner \
  --binary ./target/release/diting \
  --upstream-wpt /tmp/wpt_upstream \
  --jobs 8 --recycle-every 80 \
  --wptreport /tmp/wpt_tier_a_report/wptreport.json \
  --out /tmp/wpt_tier_a_report
```
