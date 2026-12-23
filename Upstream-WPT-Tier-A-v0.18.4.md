# Upstream WPT Tier-A 47-Suite Report (`v0.18.4`)

![Diting v0.18.4 official upstream WPT Tier-A 47-suite progression from 43.97% to 88.02%](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution-en.png)

![Zero Chromium: +486 more WPT tests passed in Diting v0.18.4](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig14-wpt-v0184-gains-en.png)

> **Scope disclosure:** This report measures **47 curated Tier-A core web-platform suites (`10,167` executable testharness cases from unmodified upstream `web-platform-tests/wpt @ 006e026e82`, with `1,757` non-testharness files excluded: 801 reftests, 273 crashtests, 485 print/ref, 81 manual/visual, 117 non-testharness)**. It is **not** the full multi-ten-thousand-file upstream WPT repository, and it shows Diting's own single-run verification rather than a competitor ranking. Interactive filterable version: [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).

## Headline single-run numbers (`v0.18.4`, measured on `ef74b575`, verified 2026-12-24)

- **All 47 suites:** **8,949 / 10,167 cases (88.02%)**, **1,459,500 / 1,469,277 subtests (99.33%)** — **+4,487 cases** vs. initial 43.97% baseline, **+486 cases (+4.78 pp)** vs. `v0.18.1` (`83.24%`), **+824 cases** vs. `v0.18.0`, and **+693 cases** vs. `v0.16.0` (single unadjusted run, **18m38s / 1,117.90s** wall time, **-19.7% faster** than `v0.18.1`'s `23m12s`; 0 retries, 0 skipped, 0 custom exclusions).
- **Non-`encoding` 46 suites:** **7,646 / 8,855 cases (86.35%, +5.46 pp vs. `v0.18.1`)**, **307,831 / 317,460 subtests (96.97%)**.
- **9 suites at 100.0% cases & 100.0% subtests:** `WebCryptoAPI` (**338 / 338 · 70,992 / 70,992 subtests**), **`url` (79 / 79, +23 new!)**, `user-timing` (59/59), `compression` (38/38), `html/webappapis/timers` (27/27), `urlpattern` (10/10), `fetch/data-urls` (5/5), `html/webappapis/structured-clone` (3/3), `html/webappapis/atob` (2/2).
- **29 suites >= 90%** (up from 16 in `v0.18.1`) · **37 suites >= 80%** (up from 29) · **27 suites gained vs. `v0.18.1`**.

## Top 12 suite breakthroughs (`v0.18.1` -> `v0.18.4`)

| Suite | `v0.18.1` | `v0.18.4` | Delta | Pass Rate |
| --- | ---: | ---: | ---: | ---: |
| `css/cssom-view` | 149 / 234 | **198 / 234** | **+49** | **84.6%** |
| `content-security-policy` | 809 / 951 | **855 / 951** | **+46** | **89.9%** |
| `resource-timing` | 107 / 167 | **151 / 167** | **+44** | **90.4%** |
| `css/cssom` | 204 / 269 | **247 / 269** | **+43** | **91.8%** |
| `intersection-observer` | 115 / 164 | **148 / 164** | **+33** | **90.2%** |
| `fetch/api` | 280 / 333 | **309 / 333** | **+29** | **92.8%** |
| `xhr` | 408 / 445 | **437 / 445** | **+29** | **98.2%** |
| `trusted-types` | 211 / 240 | **238 / 240** | **+27** | **99.2%** |
| `css/css-properties-values-api` | 75 / 107 | **100 / 107** | **+25** | **93.5%** |
| `url` | 56 / 79 | **79 / 79** | **+23** | **100.0%** |
| `workers` | 212 / 236 | **235 / 236** | **+23** | **99.6%** |
| `css/css-variables` | 37 / 65 | **59 / 65** | **+22** | **90.8%** |

Additional major gains: `cookies` +18 (`59/65`, 90.8%), `css/selectors` +15 (`263/298`, 88.3%), `FileAPI` +13 (`106/109`, 97.2%), `webmessaging` +12 (`167/168`, 99.4%), `resize-observer` +12 (`36/37`, 97.3%), `webstorage` +8 (`56/57`, 98.2%).

## Complete 47-suite visual scorecard

![Complete 47-Suite Upstream WPT Scorecard for Diting v0.18.4](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig13-wpt-47-suites-scorecard-en.png)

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
  --out /tmp/wpt_tier_a_report
```
