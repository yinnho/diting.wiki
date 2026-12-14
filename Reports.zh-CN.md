# 报告

这里放的是已经有的 Diting 报告，不是新测的结果。

当前最新正式发布版本是 [v0.14.0](https://github.com/yinnho/diting/releases/tag/v0.14.0)。`main` 上的工作区版本 `0.15.0` 尚未正式发布。

## 已有对比图

下面三张图已经在仓库 README 里公开。

### Lexbench-Headless-Browser 0.4.2

![Lexbench 0.4.2 在 1,928 项任务上的通过率：Chrome for Testing 155.0.8059.79 100.00%，Moli 1.1.28 100.00%，Diting 0.12.1 99.90%（自测，k=1，未列入官方表），Lightpanda 1.0.1 81.38%，Obscura 0.2.4 60.22%。Moli 1.1.17 在 10 月的 93.10% 已被取代，仅作历史参考。Diting 为 k=1，官方为 k=3，本图不构成官方排名。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig1-lexbench-0.4.2.png)

Diting 0.12.1（`dab532f4`）单次自测通过 1,926 / 1,928（99.90%，k=1）。Chrome for Testing 155.0.8059.79 和 Moli 1.1.28 在官方表上是 1,928 / 1,928（100.00%，k=3）。这不是官方排名。

### moli-wpt-compat 夹具集

![Diting 在 moli-wpt-compat 1,311 项夹具集上的通过率演进，从 Wave 7C 到 Wave 7G / v0.13.0。该夹具集不是完整上游 WPT。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig2-wpt-compat-evolution.png)

2026-12-12 的 v0.13.0 报告记录：默认 15s 档 **1,278 / 1,311（97.48%）**，60s 档 **1,280 / 1,311（97.64%）**。夹具集是 866 项上游加 445 项移植，不是完整上游 WPT 仓库。

同一份报告记录 WebMCP 在 15s 档为 69 / 71（97.18%），60s 档为 71 / 71（100.00%）；CDP 冒烟套件 `final12_cdp_smoke_65` 为 61 / 65。

之后已发布的数字见 [Benchmarks](Benchmarks)：v0.14.0 的上游核心套件为 866 / 870 个用例（99.54%），覆盖 18 个核心套件。这个核心套件数字同样不是完整上游 WPT。

### 速度与资源占用

![Diting 与 Headless Chrome 的速度和资源占用，团队自测。好网络 7.6×，弱网络 5.4×。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig3-selftest-efficiency.png)

这是同样 20 个页面上的团队自测，不是第三方基准。产出 Agent 可用文本的 p50：好网络 532 ms 对 4,053 ms（7.6×），弱网络 2,192 ms 对 11,854 ms（5.4×）。

## 192 站混合站点实测

这份已有结果来自本地二进制，该二进制报告为 `diting 0.15.0`，对应提交 `3dfa04a8`。它不是已发布版本的成绩。

超时为 15 秒。种子是 200 个不重复域名。其中 18 个域名对两个 Diting 目标都不可达，计入的站点是 182 个。

| 模式 | 有效页 | 按 200 个种子 | 按 182 个计入站点 | 脚本按 192 计算 | 成功页中位耗时 | 成功页中位峰值内存 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Diting fetch（默认 auto） | 133 | 133 / 200（66.5%） | 133 / 182（73.08%） | 133 / 192（69.27%） | 2.91 s | 69.8 MiB |
| Diting CDP | 117 | 117 / 200（58.5%） | 117 / 182（64.29%） | 117 / 192（60.94%） | 5.31 s | 269.0 MiB |

按计入站点拆分，fetch 中文 65 / 91，国际 68 / 91；CDP 中文 64 / 91，国际 53 / 91。

Moli 公布的基线是 103 / 192（53.6%），Chrome Headless 公布的基线是 101 / 192（52.6%）。这两项没有在这次测量里同场重跑。脚本里的「按 192」是固定除以 192，不是这里计入的 182，也不是 200 个种子。69.27% 和公布的 53.6% 不是同一分母。

## 2026-12-12 报告里的其他已有数字

WebMainBench，545 个样本，不使用 LLM：

| 批次 | 综合分 | 说明 |
| --- | ---: | --- |
| PR #78 `corrected-545` | 43.17% | 2026-12-02 合入上游；`code_edit` 90.43%（n=110） |
| 本地 `final5`，严格全量 | 44.62% | 含 `reference_error=0` |
| 本地 `final5`，有效 GT | 68.40% | 排除 `reference_error`；`code_edit` 93.43%（n=107） |

这三组 WebMainBench 数字的计分范围不同，不能合成一个数。

## 已有报告原文

- [全维度实测总报告（2026-12-12）](Full-Test-Report-20261212)
- [WPT 夹具集与 WebMCP 专项实测报告（2026-12-12）](WPT-Fixture-Report-20261212)
