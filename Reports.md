# Reports

Current published release: **[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)** (Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158). All charts below match the repository README and live [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md).

## v0.18.0 Multi-Engine Comparison Suite

### Where each agent browser is strong (6 engines × 7 dimensions)

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-en.png" width="760" alt="Where each agent browser is strong: Diting v0.18 vs Crawl4AI, Lightpanda, Chrome/Playwright, Firecrawl, and Browser Use.">
</p>

### Token cost per task (1,560 vs 18,918 tokens across 10 tasks)

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig10-token-cost-lollipop-en.png" width="760" alt="The same 10 agent tasks cost 1,560 or 18,918 tokens: Diting native primitives vs Chrome 159 / Lightpanda CDP loops.">
</p>

### Compatibility vs. Memory Footprint (Pareto Frontier)

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig11-compat-vs-memory-pareto-en.png" width="840" alt="Lexbench 0.4.2 Compatibility vs. Resident Memory Footprint Pareto Frontier.">
</p>

### Self-Hosted Agent Browser Scorecard

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig12-agent-browser-scorecard-en.png" width="840" alt="Self-Hosted Agent Browser Scorecard: 6 engines across 6 production dimensions.">
</p>

## v0.19.0 Official Upstream WPT Tier-A Charts (`92.40%`, `+445` cases, `14m33s`)

### Official upstream WPT Tier-A 47-suite evolution

![Diting v0.19.0 official upstream WPT Tier-A 47-suite progression from 43.97% to 92.40% (9,394 / 10,167 cases; 99.43% subtests; 11 suites 100%; 14m33s). Curated 47-suite core subset, not full upstream WPT.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution-en.png)

### Top 12 suite breakthroughs (`v0.18.4` -> `v0.19.0`, `+445` cases, 0 regressions)

![Zero Chromium: +445 more WPT tests passed in Diting v0.19.0 across 12 top gaining suites.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig14-wpt-v0190-gains-en.png)

### Complete 47-suite scorecard across 8 web-platform domains

![Complete 47-Suite Upstream WPT Scorecard for Diting v0.19.0: 9,394 / 10,167 (92.40%), 99.43% subtests, 11 suites 100%, 36 suites >= 90%.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig13-wpt-47-suites-scorecard-en.png)

Single unadjusted run on `v0.19.0` (`fbcd5f12`, Rust 1.101.0 + V8 15.8, `web-platform-tests @ 006e026e82`, `14m33s` / `-21.9%` vs `v0.18.4`): **9,394 / 10,167 cases (92.40%, +445 vs. `v0.18.4` with 0 regressions, +4,932 vs. baseline)**, **1,462,750 / 1,471,188 subtests (99.43%)**; non-`encoding` 46 suites **8,090 / 8,855 (91.36%)**; **11 suites at 100.0%** (`WebCryptoAPI` 338/338, `workers` 236/236, `url` 79/79, `cors` 25/25). Full breakdown: [Upstream WPT Tier-A (v0.19.0)](Upstream-WPT-Tier-A-v0.19.0), [interactive scorecard](https://diting.aginx.net/wpt.html), [`wptreport.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz), and [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md).

### v0.15.0 AI Agent token efficiency & WebMCP overview

![Diting v0.15.0 AI Agent 4-metric E2E benchmark (-92.0% context tokens), native WebMCP (-86.8% tokens), and multi-Isolate cold RSS (23.38 MB).](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig5-v0150-agent-overview-en.png)

Reproducible 10-task local agent E2E benchmark (`node bench/agent-e2e/run_agent_bench.mjs --suite core`): **10 / 10** completion, **1,517 vs. 18,907 tokens (-92.0%)**, **88.9 ms** p50 engine latency, **23.38 MB** cold `/health` RSS, **101.9 MB** peak RSS. Native WebMCP demo (`examples/webmcp-demo/`): **3 trips / 0 screenshots / 470 tokens (-86.8%)** vs. **14 trips / 3 screenshots / 3,551 tokens**.

## Additional comparison charts

### Lexbench-Headless-Browser 0.4.2

![Lexbench 0.4.2 pass rate over 1,928 tasks: Chrome for Testing 155.0.8059.79 100.00%, Moli 1.1.28 100.00%, Diting 0.12.1 99.90% (self-test, k=1, not on the official table), Lightpanda 1.0.1 81.38%, Obscura 0.2.4 60.22%. Not an official ranking.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig1-lexbench-0.4.2-en.png)

Diting passed **1,926 / 1,928 (99.90%)** in a single self-test run (`k=1`), re-verified on `v0.13`–`v0.15`. Chrome for Testing 155.0.8059.79 and Moli 1.1.28 are `1,928 / 1,928 (100.00%)` on the official `k=3` table. Official `k=3` submission requested at [`lexmount/Lexbench-Headless-Browser#43`](https://github.com/lexmount/Lexbench-Headless-Browser/issues/43). This is **not an official ranking**.

### `moli-wpt-compat` fixture set

![Diting pass rate on the moli-wpt-compat 1,311-fixture set. This fixture set is not the full upstream WPT.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig2-wpt-compat-evolution-en.png)

- `v0.15.0` (60s cap): **1,281 / 1,311 (97.71%)**, **139,123 / 139,200 subtests (99.94%)**.
- Earlier `v0.13.0` / `v0.14.0` baseline: **1,278 / 1,311 (97.48%)** at 15s cap, **1,280 / 1,311 (97.64%)** at 60s cap.
- Native WebMCP: **69 / 71 (97.18%)** at 15s cap, **71 / 71 (100.00%)** at 60s cap.
- CDP smoke (`final12_cdp_smoke_65`): **62 / 62 (100.0%)** runnable engine groups on `v0.15.0` (up from `61 / 65` on `v0.13.0`).

### Speed and resource use (team self-test)

![Diting vs Headless Chrome speed and resource use, team self-test. Good network 7.6x, slow network 5.4x.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig3-selftest-efficiency-en.png)

Team self-test on the same 20 pages (not a third-party benchmark). Time to agent-usable text p50: `532 ms` vs. `4,053 ms` on a good network (`7.6x`) and `2,192 ms` vs. `11,854 ms` on a slow network (`5.4x`).

## 192-site mixed top-sites run (pre-v0.15.0 snapshot `3dfa04a8`)

Timeout: 15 seconds. Seed list: 200 unique domains; 18 domains were unreachable for both Diting targets, so 182 sites were counted.

| Mode | Useful pages | Of 200 seeds | Of 182 counted sites | Script rate over 192 | Median time on successful pages | Median peak RSS on successful pages |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Diting fetch (default auto) | 133 | 133 / 200 (66.5%) | 133 / 182 (73.08%) | 133 / 192 (69.27%) | 2.91 s | 69.8 MiB |
| Diting CDP | 117 | 117 / 200 (58.5%) | 117 / 182 (64.29%) | 117 / 192 (60.94%) | 5.31 s | 269.0 MiB |

Fetch useful pages by region (of counted sites): Chinese `65 / 91`, international `68 / 91`. CDP: Chinese `64 / 91`, international `53 / 91`. Published Moli (`103 / 192 = 53.6%`) and Chrome Headless (`101 / 192 = 52.6%`) baselines were not rerun in this measurement and do not share the same denominator as `133 / 182`.

## WebMainBench (545 samples, no LLM)

| Batch | Overall | Note |
| --- | ---: | --- |
| PR #78 `corrected-545` | 43.17% | Merged upstream on 2026-12-02; `code_edit` 90.43% (n=110) |
| Local `final5`, strict full set | 44.62% | Includes `reference_error=0` |
| Local `final5`, valid ground truth | 68.40% | Excludes `reference_error`; `code_edit` 93.43% (n=107) |

## Historical archive (2026-12-12)

- [Full test report, 2026-12-12](Full-Test-Report-20261212)
- [WPT fixture and WebMCP report, 2026-12-12](WPT-Fixture-Report-20261212)
