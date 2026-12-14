# Reports

These are existing Diting reports. They are not new measurements.

The latest published release is [v0.14.0](https://github.com/yinnho/diting/releases/tag/v0.14.0). The workspace version `0.15.0` on `main` is not yet a published release.

## Existing comparison charts

The charts below are the ones already published in the repository README.

### Lexbench-Headless-Browser 0.4.2

![Lexbench 0.4.2 pass rate over 1,928 tasks: Chrome for Testing 155.0.8059.79 100.00%, Moli 1.1.28 100.00%, Diting 0.12.1 99.90% (self-test, k=1, not on the official table), Lightpanda 1.0.1 81.38%, Obscura 0.2.4 60.22%. The October Moli 1.1.17 figure of 93.10% is superseded and shown for history only. Diting is k=1 vs official k=3; not an official ranking.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig1-lexbench-0.4.2-en.png)

Diting 0.12.1 (`dab532f4`) passed 1,926 / 1,928 (99.90%) in a single self-test run (k=1). Chrome for Testing 155.0.8059.79 and Moli 1.1.28 are 1,928 / 1,928 (100.00%) on the official table (k=3). This is not an official ranking.

### moli-wpt-compat fixture set

![Diting pass rate on the moli-wpt-compat 1,311-fixture set, from Wave 7C to Wave 7G / v0.13.0. This fixture set is not the full upstream WPT.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig2-wpt-compat-evolution-en.png)

The 2026-12-12 report for v0.13.0 records **1,278 / 1,311 (97.48%)** at the default 15s cap and **1,280 / 1,311 (97.64%)** at the 60s cap. The fixture set is 866 upstream fixtures plus 445 ported fixtures. It is not the full upstream WPT repository.

The same report records WebMCP at 69 / 71 (97.18%) at 15s and 71 / 71 (100.00%) at 60s, and the CDP smoke suite `final12_cdp_smoke_65` at 61 / 65.

Later published figures are on [Benchmarks](Benchmarks): v0.14.0 official upstream core suites 866 / 870 cases (99.54%) across 18 core suites. That core-suite figure is also not the full upstream WPT repository.

### Speed and resource use

![Diting vs Headless Chrome speed and resource use, team self-test. Good network 7.6×, slow network 5.4×.](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig3-selftest-efficiency-en.png)

This is a team self-test on the same 20 pages, not a third-party benchmark. Time to agent-usable text p50 is 532 ms vs 4,053 ms on a good network (7.6×) and 2,192 ms vs 11,854 ms on a slow network (5.4×).

## 192-site mixed top-sites run

This existing run used a local binary that reported `diting 0.15.0`, associated with commit `3dfa04a8`. It is not a published-release result.

The timeout was 15 seconds. The seed list has 200 unique domains. 18 domains were unreachable for both Diting targets, so 182 sites were counted.

| Mode | Useful pages | Of 200 seeds | Of 182 counted sites | Script rate over 192 | Median time on successful pages | Median peak RSS on successful pages |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Diting fetch (default auto) | 133 | 133 / 200 (66.5%) | 133 / 182 (73.08%) | 133 / 192 (69.27%) | 2.91 s | 69.8 MiB |
| Diting CDP | 117 | 117 / 200 (58.5%) | 117 / 182 (64.29%) | 117 / 192 (60.94%) | 5.31 s | 269.0 MiB |

Fetch useful pages by region, of the counted sites: Chinese 65 / 91, international 68 / 91. CDP: Chinese 64 / 91, international 53 / 91.

Moli's published baseline is 103 / 192 (53.6%), and Chrome Headless's published baseline is 101 / 192 (52.6%). Those baselines were not rerun in this measurement. The script's "over 192" rates use a fixed divisor of 192, not the 182 sites counted here and not the 200 seeds. 69.27% does not use the same denominator as the published 53.6%.

## Other existing figures from the 2026-12-12 report

WebMainBench, 545 samples, no LLM:

| Batch | Overall | Note |
| --- | ---: | --- |
| PR #78 `corrected-545` | 43.17% | Merged upstream on 2026-12-02; `code_edit` 90.43% (n=110) |
| Local `final5`, strict full set | 44.62% | Includes `reference_error=0` |
| Local `final5`, valid ground truth | 68.40% | Excludes `reference_error`; `code_edit` 93.43% (n=107) |

These three WebMainBench figures use different scoring scopes and should not be collapsed into one number.

## Original reports

- [Full test report, 2026-12-12](Full-Test-Report-20261212)
- [WPT fixture and WebMCP report, 2026-12-12](WPT-Fixture-Report-20261212)
