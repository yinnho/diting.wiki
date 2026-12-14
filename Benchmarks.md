# Benchmarks

These figures are copied from the public README and the [v0.14.0 release](https://github.com/yinnho/diting/releases/tag/v0.14.0). They are not a new measurement.

The latest published release is **v0.14.0**. Numbers from the unreleased `v0.15.0` tree on `main` are labeled as unreleased below.

## Lexbench-Headless-Browser 0.4.2

The suite has 1,928 tasks.

| Engine | Version | Passed / Total | Pass rate | Source |
| --- | --- | ---: | ---: | --- |
| Chrome for Testing | 155.0.8059.79 | 1,928 / 1,928 | 100.00% | Lexbench official table, k=3 |
| Moli | 1.1.28 | 1,928 / 1,928 | 100.00% | Lexbench official table, k=3 |
| Diting | 0.12.1 (`dab532f4`) | 1,926 / 1,928 | 99.90% | Self-test, single run k=1, not on the official table |
| Lightpanda | 1.0.1 | 1,569 / 1,928 | 81.38% | Lexbench official table, k=3 |
| Obscura | 0.2.4 | 1,161 / 1,928 | 60.22% | Lexbench official table, k=3 |

Diting's run count and environment differ from the official k=3 runs, and Diting is not on the official table. This is **not an official ranking**.

The two remaining Diting tasks require `Browser.getVersion().product` to contain `"Chrome"`. Diting reports `diting/<version>`.

## Web platform tests on the published release

The v0.14.0 release notes report official upstream `web-platform-tests` **core suites** at **866 / 870 cases (99.54%)** across 18 core suites. That is not the full upstream WPT repository, and it should not be compared with a full-WPT engine score.

The `moli-wpt-compat` fixture suite is 1,311 fixtures (866 upstream + 445 ported), not the full upstream WPT. The v0.14.0 discussion notes 1,278 / 1,311 (97.48%) at the default 15s cap and 1,280 / 1,311 (97.64%) at the 60s cap.

## Unreleased v0.15.0 tree

The README section for the unreleased `v0.15.0` tree reports 867 / 870 cases (99.66%) and 65,660 / 65,664 subtests (99.99%) across the same 18 core suites. Those figures are from `main`, not from a published release. The installer still installs v0.14.0.

## Agent E2E suite on v0.14.0

The README's reproducible 10-task agent suite on v0.14.0 reports 10 / 10 completion for Diting native primitives, engine latency p50 88.9 ms, cold / peak RSS 43.5 MB / 101.9 MB, and 1,517 LLM context tokens against 18,907 for a CDP screenshot and DOM loop. This is the project's own suite.

## Existing report pages

Charts and the earlier report figures, including the 192-site mixed run, are on [Reports](Reports) and [报告（中文）](Reports.zh-CN).
