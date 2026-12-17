# Benchmarks

All figures below correspond to the latest published release **[v0.16.0](https://github.com/yinnho/diting/releases/tag/v0.16.0)** (`5c113cca` / `34410c5b` / `d1e66062`) unless explicitly labeled as an earlier measurement. Scope boundaries and caveats are stated next to every number.

## 1. Official upstream `web-platform-tests` Tier-A 47-suite core pack (`v0.16.0`)

Measured in a single unadjusted run against unmodified official Python `wptserve` (`web-platform-tests @ 006e026e82`, `10,167` executable testharness cases; `1,757` non-testharness files excluded). **This is a curated 47-suite core web-platform subset, not the full multi-ten-thousand-file upstream WPT repository.**

| Scope | Cases Passed | Case Rate | Subtests Passed | Subtest Rate |
| --- | ---: | ---: | ---: | ---: |
| **All 47 Tier-A suites** | **8,256 / 10,167** | **81.20%** | **1,449,414 / 1,465,330** | **98.91%** |
| **Non-`encoding` 46 suites** | **6,962 / 8,855** | **78.62%** | **297,817 / 313,602** | **94.97%** |

- Progression from initial Tier-A baseline: **43.97% -> 81.20% (+3,794 cases; +897 vs. `v0.15.0`)**.
- **6 suites at 100%** (`WebCryptoAPI` 338/338 · 70,992/70,992 subtests, `user-timing` 59/59, `html/webappapis/timers` 27/27, `urlpattern` 10/10, `structured-clone` 3/3, `atob` 2/2), **13 suites >= 90%**, **28 suites >= 80%**.
- Full suite-by-suite table and repro command: [Upstream WPT Tier-A (v0.16.0)](Upstream-WPT-Tier-A-v0.16.0), [interactive scorecard](https://diting.aginx.net/wpt.html), and live [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md).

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
