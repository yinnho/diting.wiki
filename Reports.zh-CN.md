# 图表与报告（中文）

当前最新正式发布版本：**[v0.19.0](https://github.com/yinnho/diting/releases/tag/v0.19.0)**（Rust 1.101.0 · Edition 2024 · V8 15.8 / Chrome 158）。以下图表均与仓库 README 及实时 [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md) 保持一致。

## v0.18.0 多竞品横向对比系列图

### 主流 Agent 浏览器引擎实力对比（6 引擎 × 7 维度）

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig9-v0180-engine-comparison-zh.png" width="760" alt="主流 Agent 浏览器引擎横向对比雷达图。">
</p>

### 10 项真实任务 Token 账单对比（1,560 vs 18,918 Token）

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig10-token-cost-lollipop-zh.png" width="760" alt="同样的 10 个 Agent 任务，消耗 1,560 还是 18,918 Token 对比图。">
</p>

### 网页兼容性 vs 内存占用帕累托前沿

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig11-compat-vs-memory-pareto-zh.png" width="840" alt="Lexbench 0.4.2 兼容性与内存占用帕累托黄金象限对比图。">
</p>

### 自托管 Agent 浏览器实战总榜

<p align="center">
  <img src="https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig12-agent-browser-scorecard-zh.png" width="840" alt="自托管 Agent 浏览器实战总榜（6 引擎 × 6 指标）。">
</p>

## v0.19.0 官方上游 WPT Tier-A 核心图表（`92.40%`，`+445` 题，`14m33s`）

### 官方上游 WPT Tier-A 47 套件实测演进

![Diting v0.19.0 官方上游 WPT Tier-A 47 套件演进（43.97% -> 92.40%，9,394 / 10,167 用例，子断言 99.43%，11 套件 100%，14m33s）。明确说明为精选 47 套件核心子集，非完整上游 WPT。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution.png)

### 涨幅 Top 12 套件跃升对比（`v0.18.4` -> `v0.19.0`，`+445` 题，0 回归）

![零 Chromium，Diting v0.19.0 较 v0.18.4 再多过 445 道官方 WPT 涨幅 Top 12 套件。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig14-wpt-v0190-gains-zh.png)

### 全量 47 套件 8 大能力域完整成绩单

![Diting v0.19.0 官方上游 WPT 全量 47 套件完整成绩单：9,394 / 10,167（92.40%）、子断言 99.43%、11 套件 100%、36 套件 >= 90%。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig13-wpt-47-suites-scorecard-zh.png)

`v0.19.0`（提交 `fbcd5f12`，Rust 1.101.0 + V8 15.8，`web-platform-tests @ 006e026e82`，单次耗时 `14m33s` / 再提速 `-21.9%`）单次无重试实测：**9,394 / 10,167 用例（92.40%，较 `v0.18.4` +445 题且全 47 套件零回归、较基线 +4,932 题）**、**1,462,750 / 1,471,188 子断言（99.43%）**；排除 `encoding` 后其余 46 套件首次突破 **91.36%**（`8,090 / 8,855`）；**11 套件 100.0% 满分**（含 `WebCryptoAPI` 338/338、`workers` 236/236、`url` 79/79、`cors` 25/25）。详见 [Upstream WPT Tier-A (v0.19.0)](Upstream-WPT-Tier-A-v0.19.0)、[交互看板](https://diting.aginx.net/wpt.html)、[`wptreport.json.gz`](https://diting.aginx.net/wpt/wptreport-v0.19.0-tier-a-47-suites.json.gz) 与 [`SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md)。

### v0.15.0 Agent Token 效率与多 Isolate 总览

![Diting v0.15.0 AI Agent 4 维实测（上下文 Token -92.0%）、原生 WebMCP（Token -86.8%）及冷启动 RSS 23.38 MB。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig5-v0150-agent-overview.png)

仓内 10 项多步 Agent 基准（`node bench/agent-e2e/run_agent_bench.mjs --suite core`）：**10 / 10** 全过，上下文 Token **1,517 vs. 18,907（-92.0%）**，引擎 p50 **88.9 ms**，冷启动 `/health` RSS **23.38 MB**，峰值 RSS **101.9 MB**。原生 WebMCP 示例（`examples/webmcp-demo/`）：从 **14 轮 / 3 截图 / 3,551 Token** 降至 **3 轮 / 0 截图 / 470 Token（-86.8%）**。

## 其他基准与对照图表

### Lexbench-Headless-Browser 0.4.2

![Lexbench 0.4.2 1,928 任务通过率对照（Diting 为 k=1 自测，未在官方 k=3 榜单，非官方排名）。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig1-lexbench-0.4.2.png)

Diting 单次全量自测（`k=1`）通过 **1,926 / 1,928（99.90%）**，并在 `v0.13`–`v0.15` 复验；Chrome for Testing 155.0.8059.79 与 Moli 1.1.28 在官方榜单（`k=3`）上为 `1,928 / 1,928（100.00%）`。我们已提交官方 `k=3` 纳榜申请（[`lexmount/Lexbench-Headless-Browser#43`](https://github.com/lexmount/Lexbench-Headless-Browser/issues/43)），当前**不是官方排名**。

### `moli-wpt-compat` 夹具集

![Diting 在 moli-wpt-compat 1,311 项夹具集上的通过率演进。该夹具集不是完整上游 WPT。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig2-wpt-compat-evolution.png)

- `v0.15.0`（60s 档）：**1,281 / 1,311（97.71%）**，子断言 **139,123 / 139,200（99.94%）**。
- 早期 `v0.13.0` / `v0.14.0` 基线：默认 15s 档 **1,278 / 1,311（97.48%）**，60s 档 **1,280 / 1,311（97.64%）**。
- 原生 WebMCP：15s 档 **69 / 71（97.18%）**，60s 档 **71 / 71（100.00%）**。
- CDP 冒烟套件 `final12_cdp_smoke_65`：`v0.15.0` 可运行引擎组 **62 / 62（100.0%）** 通过（`v0.13.0` 为 `61 / 65`）。

### 速度与资源占用（团队自测）

![Diting 与 Headless Chrome 的速度和资源占用，团队自测。好网络 7.6×，弱网络 5.4×。](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig3-selftest-efficiency.png)

同一组 20 个页面的团队自测，非第三方基准。产出 Agent 可用文本 p50：好网络 `532 ms` 对 `4,053 ms`（`7.6×`），弱网络 `2,192 ms` 对 `11,854 ms`（`5.4×`）。

## 192 站混合站点实测（v0.15.0 发布前快照 `3dfa04a8`）

超时 15 秒；种子 200 个不重复域名，其中 18 个对两个 Diting 目标均不可达，计入 182 站。

| 模式 | 有效页 | 按 200 种子 | 按 182 计入站点 | 脚本按 192 计算 | 成功页中位耗时 | 成功页中位峰值内存 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Diting fetch（默认 auto） | 133 | 133 / 200（66.5%） | 133 / 182（73.08%） | 133 / 192（69.27%） | 2.91 s | 69.8 MiB |
| Diting CDP | 117 | 117 / 200（58.5%） | 117 / 182（64.29%） | 117 / 192（60.94%） | 5.31 s | 269.0 MiB |

按计入站点拆分：fetch 中文 `65 / 91`、国际 `68 / 91`；CDP 中文 `64 / 91`、国际 `53 / 91`。Moli 公布基线（`103 / 192 = 53.6%`）与 Chrome Headless（`101 / 192 = 52.6%`）未在本次同场重跑，分母亦不同，不作直接对比。

## WebMainBench（545 样本，无 LLM）

| 批次 | 综合分 | 说明 |
| --- | ---: | --- |
| PR #78 `corrected-545` | 43.17% | 2026-12-02 合入上游；`code_edit` 90.43%（n=110） |
| 本地 `final5`，严格全量 | 44.62% | 含 `reference_error=0` |
| 本地 `final5`，有效 GT | 68.40% | 排除 `reference_error`；`code_edit` 93.43%（n=107） |

## 历史存档（2026-12-12 原文）

- [全维度实测总报告（2026-12-12）](Full-Test-Report-20261212)
- [WPT 夹具集与 WebMCP 专项实测报告（2026-12-12）](WPT-Fixture-Report-20261212)
