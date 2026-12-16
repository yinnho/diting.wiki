> 本页是 2026-12-12 已有的《Diting 信息引擎 WPT 夹具集与 WebMCP 专项实测报告》，按当时原文发布，不是最新一轮实测。原文实测基线是 `diting v0.13.0`（`695f6df8`）。当前最新正式发布是 [v0.15.0](https://github.com/yinnho/diting/releases/tag/v0.15.0)，最新 47 套件上游 WPT 实测见 [Upstream WPT Tier-A (v0.15.0)](Upstream-WPT-Tier-A-v0.15.0)。这里的 `moli-wpt-compat` 是 1,311 项夹具集，不是完整上游 WPT。

# Diting 信息引擎 WPT 夹具集与 WebMCP 专项实测报告（对外宣传核校版）

> **说明**：本文为 WPT 夹具集与 WebMCP 专项精简版，已与总包 [diting-全维度测试报告-宣传总包-20261212.md](diting-全维度测试报告-宣传总包-20261212.md) 保持 100% 口径一致。  
> **实测基线**：`diting v0.13.0`（核心引擎实测提交 `695f6df8`，2026-12-12，macOS arm64 Release 单二进制 ~108 MB，零 Chromium、零 Docker）  
> **产品定位**：面向 AI Agent 的纯 Rust **信息引擎（Information Engine）**——引擎优先、本地 / 自托管、单二进制交付，不按“浏览器”或“Chrome 替代品”定位。  
> **测试范围**：`moli-wpt-compat` **1,311 项可执行 WPT 兼容夹具集**（`upstream` 866 项 + `ported` 445 项，非数万文件的完整上游 WPT 仓库）+ `moli-cdp-smoke` 65 组冒烟套件。

---

## 一、核心数据速览

| 核心指标 | 实测成绩 | 口径说明 |
| :--- | :---: | :--- |
| **`moli-wpt-compat` 1,311 项夹具（默认 15s 档）** | **1,278 / 1,311（97.48%）** | 33 个子套件 100% 满分 |
| **`moli-wpt-compat` 1,311 项夹具（60s 档）** | **1,280 / 1,311（97.64%）** | **34 个子套件 100% 满分**（2 项差值为内置多轮 4s 等待的跨域 WebMCP 用例） |
| **剔除 27 项第三方夹具硬编码后的有效通过率** | **1,280 / 1,284（99.69%）** | 60s 档；剩余仅 2 项规范自相矛盾 `known_fail` + 2 项架构/绑定级待演进项 |
| **WebMCP（AI Agent 原生协议，默认开启）** | **15s 档 69 / 71（97.18%）**<br>**60s 档 71 / 71（100.00%）** | 命令式 API + 声明式表单工具 + CDP `WebMCP` 域全链路通过 |
| **WebCryptoAPI（含纯 Rust Ed448 / X448 / AES-192）** | **205 / 205（100.00%）** | 现代密码学套件全绿 |
| **HTML 规范核心子套件（`upstream/html`）** | **139 / 139（100.00%）** | 表单、集合、控件、事件与导航行为全绿 |
| **CDP 冒烟套件（`final12_cdp_smoke_65`）** | **61 / 65（可运行 61 / 62 = 98.4%）**<br>**6 核心组 269 / 269（100%）** | 0 timeout、0 panic |

---

## 二、34 个 100% 满分核心子套件（60s 档）

| 能力领域 | 100% 满分 WPT 夹具子套件（通过数 / 总数） |
| :--- | :--- |
| **AI Agent 交互** | `upstream/webmcp`（60s 档 71/71；默认 15s 档 69/71） |
| **密码学与安全** | `upstream/WebCryptoAPI`（205/205）、`ported/crypto`（1/1）、`ported/content-security-policy`（3/3，含 Report-Only）、`upstream/content-security-policy`（1/1） |
| **HTML / DOM / CSS** | `upstream/html`（139/139）、`upstream/dom`（66/66）、`upstream/css`（4/4，CSS Properties & Values API）、`ported/html`（5/5）、`ported/domparsing`（1/1）、`ported/selection`（1/1）、`upstream/intersection-observer`（1/1） |
| **网络与通信** | `upstream/fetch`（31/31）、`upstream/xhr`（15/15）、`ported/websockets`（12/12）、`upstream/webmessaging`（12/12）、`ported/webmessaging`（7/7）、`ported/streams`（1/1）、`ported/encoding`（2/2） |
| **导航与 URL** | `ported/navigation`（29/29）、`upstream/url`（17/17）、`ported/location`（16/16）、`ported/history`（7/7）、`ported/url`（4/4） |
| **存储与文件** | `upstream/FileAPI`（27/27）、`upstream/webstorage`（18/18）、`ported/indexeddb`（17/17）、`ported/cookies`（5/5）、`ported/webstorage`（1/1） |
| **并发与性能** | `ported/sharedworker`（12/12）、`upstream/hr-time`（8/8）、`upstream/resource-timing`（1/1）、`ported/performance`（1/1）、`ported/harness`（3/3） |

---

## 三、剩余 31 项（60s 档）透明归因

| 分类 | 数量 | 客观说明 |
| :--- | :---: | :--- |
| **第三方夹具硬编码 / 平台画像差异** | 26 | 夹具写死第三方细节（特定 boundary、Windows 平台头、`en-US`、`1920×1080`、占位空 PNG 等），本引擎返回真实标准值，按设计不迎合修改 |
| **夹具布局坐标假设** | 1 | `drag-contenteditable-range-basic` 假设 `<p>` 无默认 `margin-top: 16px` 导致 `(15, 15)` 落点偏差 |
| **上游 WPT 规范自相矛盾项** | 2 | 2 项旧测试要求 Worker 内暴露 `SharedWorker`，与现行 WHATWG HTML `[Exposed=Window]` 冲突（参考基线已标为 `known_fail`） |
| **架构 / 底层绑定级待演进项** | 2 | Worker 同步死循环抢占式中断（需独立 OS 线程 + Isolate）；`document.all(arg)`（受限 `v8 152` 未导出 `MarkAsUndetectable`） |

---

## 四、演进里程碑（零回归连续攻坚）

| 阶段 | 核心突破 | `moli-wpt-compat`（/ 1,311） | 通过率 |
| :--- | :--- | :---: | :---: |
| Wave 7C 摸底收口 | DOM / IDL 基础对齐 | 899 | 68.57% |
| Wave 7D | Worker 隔离域 + WebMCP 全链路（命令式/声明式/CDP） | 973 | 74.22% |
| Wave 7E-1 | 纯 Rust Ed448/X448 + AES-192，WebCryptoAPI 100% | 1,038 | 79.18% |
| Wave 7E-2 ~ 7E-7 | FileAPI/拖拽、HTML、Fetch/XHR/WS、Navigation、SharedWorker、URL/IndexedDB | 1,252 | 95.50% |
| Wave 7F | 独立 WPT 运行器入库 + CSP Report-Only + 20 项单点 | 1,273（60s: 1,275） | 97.10%（97.25%） |
| **Wave 7G（`v0.13.0`）** | **CSS Properties & Values 归一化 + HTMLFormElement 具名覆盖** | **1,278（60s: 1,280）** | **97.48%（97.64%）** |

---

## 五、一键复现命令

```sh
cargo build --release -p diting-browser --features stealth,screenshot --bin diting
cargo build --release --manifest-path tools/diting-wpt-runner/Cargo.toml
# 默认 15s 档（1,278 / 1,311）
target/release/diting-wpt-runner --binary target/release/diting --out /tmp/wpt_run --jobs 4 --recycle-every 50
# WebMCP 2 项长超时跨域用例（60s 档，补齐至 1,280 / 1,311 与 WebMCP 71/71）
target/release/diting-wpt-runner --binary target/release/diting \
  --case chromium-webmcp-imperative-exposed-to-cross-origin-child,chromium-webmcp-imperative-exposed-to-defaults-cross-origin \
  --hard-timeout-cap-ms 60000 --out /tmp/wpt_webmcp_60s
```
