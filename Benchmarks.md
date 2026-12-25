# Benchmarks

The latest published release is **[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)** (Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158). Each measurement below states the exact release and scope it was measured on.

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-en.png" width="760" alt="Where each agent browser is strong: Diting v0.18 vs Crawl4AI, Lightpanda, Chrome/Playwright, Firecrawl, and Browser Use across 7 real-world dimensions.">
</p>

## 0. Independent Third-Party WebStone Results (`v0.18.2`), Rust 1.101 + V8 15.8 Perf (`v0.19.0`) & Memory (`v0.16.3`)

### Official Third-Party WebStone Leaderboard (Maintainer-Verified on `v0.18.2`, Dec 2026)

- **WebMainBench (545 frozen pages, [`lexmount/webstone-site#56`](https://github.com/lexmount/webstone-site/pull/56#issuecomment-7979093738))**:

| Browser | Overall | Text | Code | Formulas | Table Content | Table Structure | Mean ms | p50 ms | p95 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Diting 0.18.2** | **67.53** | **60.33** | 91.13 | **86.70** | **55.79** | **43.70** | **463** | **103** | 1,326 |
| Moli 1.1.31 | 55.53 | 41.66 | **91.76** | 63.41 | 49.37 | 31.43 | 475 | 450 | 775 |
| Chromium 156.0.8078.108 | 49.86 | 38.77 | 78.66 | 46.32 | 55.26 | 30.32 | 1,968 | 1,463 | 2,120 |
| Lightpanda 1.0.6 | 47.27 | 41.54 | 87.73 | 28.87 | 47.43 | 30.78 | 794 | 378 | 5,336 |
| Kitesurf Beta (2026.11.15) | 46.19 | 37.09 | 76.26 | 46.56 | 46.39 | 24.62 | 617 | 580 | 784 |
| Obscura 0.2.8 | 39.04 | 41.89 | 81.82 | 71.40 | 0.07 | 0.01 | 528 | 452 | 1,069 |

- **LexBench Web Fetch (532 live tasks, [live leaderboard](https://webstone.lexmount.io/?track=webfetch) · [`lexmount/webstone#515`](https://github.com/lexmount/webstone/pull/515))**: Diting `0.18.2` led all 6 local configurations at **69.2% Full content** and **83.3% Main content** (prior to `v0.18.5`/`v0.19.0` improvements).

### Rust 1.101.0 + Edition 2024 + V8 `15.8.62.23` benchmarks (`v0.19.0`, Release binary `@ fbcd5f12`)

| Workload | Pre-1.101 Baseline | `v0.19.0` (Rust 1.101 + V8 15.8) | Delta |
| --- | ---: | ---: | ---: |
| Tailwind 4K (4,000-node CSS/DOM/layout) | `570.6 ms` | **`108.7 ms`** | **`5.25×` faster** (`-18.5%` vs V8 15.2) |
| `dispatchEvent` 5K | `192.63 ms` | **`19.25 ms`** | **`10.0×` faster** |
| `getComputedStyle` 1500 | `39.75 ms` | **`15.75 ms`** | **`2.52×` faster** |
| Reflow 5× | `108.4 ms` | **`67.5 ms`** | **`-37.7%`** (`-17.8%` vs V8 15.2) |
| Cold start / Viewport PNG screenshot | — | **`77.0 ms` / `11.3 ms`** | Fast PNG `9.3 ms`, clip `1.3 ms` |
| Binary size / Leaked host paths (`trim-paths`) | — | **`120.82 MB` / `0`** | Single binary, zero host paths |

- **WebStone Headless / Playwright verification (`v0.19.0` / `fbcd5f12`):** L2 `web_platform` **181 / 181 (100.0%)** in `13.3s`, L1 `raw_cdp` **374 / 375 (99.7%)** in `12.8s`, Playwright L1+L2 **133 / 133 (100.0%)** in `22.5s`.

### Native V8 kernel benchmarks (`v0.17.0`, Release binary `@ 0d44cfcb`)

| Workload | Before Kernel Overhaul | `v0.17.0` | Delta |
| --- | ---: | ---: | ---: |
| DOM 1500 JS latency | `120.7 ms` | **`18.4 ms`** | **`6.56×` faster** (CPU `-71.8%`) |
| `getComputedStyle` hot path | baseline | **`12.99×` faster** | Native realm cache + zero WeakMap |
| 600-control `/state` extraction | baseline | **`5.15×` faster** | Native `DomTree` + layout walk |
| 3 real-world SPAs (wall-clock) | `12.34 s` | **`6.62 s`** | **`-46.4%`** |
| 3 real-world SPAs (CPU time) | `9.87 s` | **`4.59 s`** | **`-53.5%`** |
| 4-tab idle CPU | — | **`0.01 s / 2 s`** | Effectively idle |

### Memory footprint & `1→N` V8 pooling (`v0.16.3`, macOS `vmmap` PhysFP / RSS, `DITING_EPHEMERAL=1`)

| Scenario | Before (`v0.16.0`) | `v0.16.3` (`K=4` default) | `v0.16.3` (`K=8` high-density) | Delta |
| --- | ---: | ---: | ---: | ---: |
| **Cold start (0 sessions)** | 32.5 MB (58.3 MB RSS) | **7.2 MB** (11.9 MB RSS, 12T) | **7.1 MB** (11.8 MB RSS, 12T) | **-78.0% PhysFP** |
| **10 concurrent V8 sessions** | 125.0 MB (164.1 MB RSS, 26T) | **67.5 MB** (+5.00 MB/tab) | **56.2 MB** (+3.74 MB/tab) | **-46.0% / -55.0%** |
| **After closing all 10 sessions** | 203.9 MB | **14.9 MB** (16T) | **15.3 MB** (16T) | **-92.7% / -92.5%** |
| **Full Heavy GitHub SPA (3,077 nodes)** | ~218 MB | **84.9 MB → 23.7 MB** closed | **90.3 MB → 22.8 MB** closed | **-61.1% live** |

Sequential 4 heavy SPAs (`github` → `bilibili` → `zhihu` → `juejin`, `K=4`): Diting post-close PhysFP stays flat at **`23.7 → 23.6 → 24.8 → 25.0 MB`** (vs. Lightpanda 1.0.9's `38.7 → 57.6 → 60.3 → 51.1 MB`; scope note: Lightpanda has no CSS/layout/font/screenshot engine and supports 1 BrowserContext, while Diting runs full CSS/layout/CPU-paint and 10 isolated contexts).

## 1. Official upstream `web-platform-tests` Tier-A 47-suite core pack (`v0.19.0`)

Measured in a single unadjusted run against unmodified official Python `wptserve` (`web-platform-tests @ 006e026e82`, `10,167` executable testharness cases; `1,757` non-testharness files excluded; `14m33s / 872.79s`, **-21.9% faster** than `v0.18.4` and **-37.3% faster** than `v0.18.1`). **This is a curated 47-suite core web-platform subset, not the full multi-ten-thousand-file upstream WPT repository.**

| Scope | Cases Passed | Case Rate | Subtests Passed | Subtest Rate |
| --- | ---: | ---: | ---: | ---: |
| **All 47 Tier-A suites** | **9,394 / 10,167** | **92.40%** | **1,462,750 / 1,471,188** | **99.43%** |
| **Non-`encoding` 46 suites** | **8,090 / 8,855** | **91.36%** | **311,140 / 319,371** | **97.42%** |

- Progression from initial Tier-A baseline: **43.97% -> 92.40% (+4,932 cases; +445 vs. `v0.18.4` with 0 regressions, +931 vs. `v0.18.1`, +1,138 vs. `v0.16.0`)**.
- **11 suites at 100%** (`WebCryptoAPI` 338/338 · 70,992/70,992 subtests, **`workers` 236/236**, `url` 79/79, `user-timing` 59/59, `compression` 38/38, `html/webappapis/timers` 27/27, **`cors` 25/25**, `urlpattern` 10/10, `fetch/data-urls` 5/5, `structured-clone` 3/3, `atob` 2/2), **36 suites >= 90%**, **41 suites >= 80%**.
- Full suite-by-suite table, raw `wpt.fyi` report ([`wptreport-v0.19.0-tier-a-47-suites.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz)), and repro command: [Upstream WPT Tier-A (v0.19.0)](Upstream-WPT-Tier-A-v0.19.0), [interactive scorecard](https://diting.aginx.net/wpt.html), and live [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md).

## 2. Official upstream WPT 18-suite baseline (`@ 645ac95d20`)

- **867 / 870 cases (99.66%)**, **65,660 / 65,664 subtests (99.99%)**, **17 / 18 suites at 100%** — matching **100.00% of real Chrome 157's 867-case ceiling** on the same checkout. (18-suite subset, not full WPT.)

## 3. `moli-wpt-compat` fixture set & CDP smoke (`v0.15.0`)

- **`moli-wpt-compat` (1,311 fixtures: 866 upstream + 445 ported, not full WPT):**
  - 60s cap: **1,281 / 1,311 (97.71%)**, **139,123 / 139,200 subtests (99.94%)**, 34 core sub-suites at 100%.
  - Default 15s cap (recorded on `v0.13.0` / `v0.14.0`): **1,278 / 1,311 (97.48%)**.
- **Native WebMCP:** **71 / 71 (100.00%)** at 60s cap (`69 / 71 = 97.18%` at 15s cap).
- **CDP smoke (`final12_cdp_smoke_65`):** **62 / 62 (100.0%)** runnable engine groups passing (0 panics; 6 core groups `269 / 269`).

## 4. AI Agent 4-Metric E2E suite (local repro, <5s)

Run locally via `node bench/agent-e2e/run_agent_bench.mjs --suite core` (10 Online-Mind2Web-style multi-step tasks; this is the project's own reproducible suite):

| Metric | Diting Native Primitives | CDP Screenshot + DOM Loop | Delta |
| --- | ---: | ---: | ---: |
| Task Completion | **10 / 10 (100%)** | 10 / 10 (100%) | Parity |
| LLM Context Tokens | **1,517** | 18,907 | **-92.0% (12.5x leaner)** |
| Engine p50 Latency | **88.9 ms** | 186.8 ms | **1.95x faster** |
| Cold `/health` RSS / Idle CPU | **23.38 MB / 0.00%** | — | Zero Worker threads on non-Worker pages |
| Peak RSS across 10 tasks | **101.9 MB** | — | Single local process |

- **Native WebMCP GPU procurement demo (`examples/webmcp-demo/`):** drops from **14 round-trips / 3 screenshots / 274 KB / 3,551 tokens** to **3 round-trips / 0 screenshots / 1.8 KB / 470 tokens (-86.8%)**.

## 5. Lexbench-Headless-Browser 0.4.2

The suite has 1,928 tasks.

| Engine | Version | Passed / Total | Pass rate | Source |
| --- | --- | ---: | ---: | --- |
| Chrome for Testing | 155.0.8059.79 | 1,928 / 1,928 | 100.00% | Lexbench official table, k=3 |
| Moli | 1.1.28 | 1,928 / 1,928 | 100.00% | Lexbench official table, k=3 |
| Diting | 0.12.1 (`dab532f4`, re-verified v0.13–v0.15) | 1,926 / 1,928 | 99.90% | Self-test, single run k=1, not on official table |
| Lightpanda | 1.0.1 | 1,569 / 1,928 | 81.38% | Lexbench official table, k=3 |
| Obscura | 0.2.4 | 1,161 / 1,928 | 60.22% | Lexbench official table, k=3 |

Diting's run count (`k=1`) and environment differ from the official `k=3` runs, and Diting is not on the official table yet (official submission requested in [`lexmount/Lexbench-Headless-Browser#43`](https://github.com/lexmount/Lexbench-Headless-Browser/issues/43)). This is **not an official ranking**.

The only 2 failing tasks assert that `Browser.getVersion().product` contains `"Chrome"`; Diting honestly reports `diting/<version>`.

## Charts & historical reports

See [Reports](Reports) and [报告（中文）](Reports.zh-CN) for full charts (`fig1`–`fig5`), the 192-site mixed run, and WebMainBench figures.
