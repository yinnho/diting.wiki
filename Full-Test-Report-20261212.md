> 本页是 2026-12-12 已有的《Diting 信息引擎全维度实测总报告》，按当时原文发布，不是最新一轮实测。原文写作时的发布版本是 `diting v0.13.0`。当前最新正式发布是 [v0.15.0](https://github.com/yinnho/diting/releases/tag/v0.15.0)，最新 47 套件实测见 [Upstream WPT Tier-A (v0.15.0)](Upstream-WPT-Tier-A-v0.15.0)。
>
> 原文 Lexbench 对照表里的 Moli 1.1.17（93.10%）是当时官方 0.4.2 报告中的数字，后来已被 Moli 1.1.28 的 1,928 / 1,928（100.00%，k=3）取代。当前官方对照见 [Benchmarks](Benchmarks)。

# Diting 信息引擎全维度实测总报告（对外宣传核校版）

> **当前发布版本**：`diting v0.13.0`（基于 `main` @ `695f6df8` 升版，2026-12-12，Apache-2.0 开源）  
> **产品定位**：面向 AI Agent 的纯 Rust **信息引擎（Information Engine）**——引擎优先、本地 / 自托管、单二进制交付（~108 MB），零 Chromium、零 Docker。**不按“浏览器”或“Chrome / 无头浏览器替代品”定位**；CDP / Playwright 是生态接入层，而非产品身份。  
> **核校原则**：每项数据均标明**实测提交、测试口径、时间与边界条件**，可直接交由市场、运营与社区同事使用。

---

## 一、七大核心实测成绩总览

| 维度 | 评测基准与样本范围 | 实测基线 | Diting 实测成绩 | 关键口径说明 |
| :--- | :--- | :--- | :---: | :--- |
| **1. 驱动与协议生态兼容** | **Lexbench-Headless-Browser 0.4.2**（1,928 项任务） | `0.12.1` @ `dab532f4`（12-06） | **1,926 / 1,928（99.90%）** | 17/18 子集 100%；竞品数据引自官方 0.4.2 报告（`k=3`），Diting 为单次运行（`k=1`） |
| **2. Web 平台兼容夹具集** | **`moli-wpt-compat`**（1,311 项 WPT 夹具：`upstream` 866 + `ported` 445） | `695f6df8`（12-12） | **默认 15s 档 1,278 / 1,311（97.48%）**<br>**60s 档 1,280 / 1,311（97.64%）** | 非完整上游 WPT（数万文件），为 1,311 项兼容夹具集；33 套件（60s 档 34 套件）满分 |
| **3. AI Agent 原生 WebMCP** | `moli-wpt-compat` `upstream/webmcp`（71 项） | `695f6df8`（12-12） | **默认 15s 档 69 / 71（97.18%）**<br>**60s 档 71 / 71（100.00%）** | 命令式 API + 声明式表单工具 + CDP `WebMCP` 域，默认开启；2 项跨域用例内置多轮 4s 等待 |
| **4. CDP 深度语义冒烟** | `moli-cdp-smoke`（65 组全量 + 6 核心组） | `final12_cdp_smoke_65`（12-11） | **61 / 65 通过（可运行引擎组 61 / 61 = 100.0%）**<br>**6 核心组 269 / 269（100%）** | 0 timeout、0 panic；其余 4 组均为非引擎/私有启动器/APFS 环境项 |
| **5. 网页正文与结构化提取** | **WebMainBench**（545 样本，无 LLM） | PR #78（12-02 合入）& 本地 `final5` | **PR #78 `corrected-545`：综合 43.17%、`code_edit` 90.43%（n=110）**<br>**本地 `final5`：严格全量 44.62% / 有效 GT 68.40%（`code_edit` 93.43%, n=107）** | 纯本地引擎无大模型消耗；`auto` 档单页 p50 **12.3 ms** |
| **6. 速度 / 内存 / 空载功耗** | 自测对比 Headless Chrome（同 20 页） | 本地实测 | **快 5.4×（弱网）~ 7.6×（好网）**<br>**冷启动 ~25 MB / 空载 CPU 0.00%** | 重度 JS ~150 MB（Chrome ~2 GB/页）；冷启动快 2.4× |
| **7. 工程质量与自动化门禁** | Workspace 单元与契约测试 + CI | `695f6df8`（CI 5/5 全绿） | **3,000+ 单测 + 5 道门禁 + 0 警告** | DOM 子树变更 Release ~9.5 µs；独立 WPT 运行器随仓开源可复现 |

---

## 二、七大实测报告详情

### 报告 1：Lexbench 0.4.2 生态兼容四引擎对照（测于 `0.12.1` @ `dab532f4`，2026-12-06）

在开源基准 [Lexbench-Headless-Browser 0.4.2](https://github.com/lexmount/Lexbench-Headless-Browser) 全量 **1,928 项任务**中（覆盖原生 CDP、WebDriver Classic、14 套主流外部驱动/工具套件及 3 套 L2 Web 平台语义套件）：

| 引擎 | 测试版本 | 通过 / 总数 | 通过率 | 测试方式 |
| :--- | :--- | :---: | :---: | :--- |
| **Diting** | **0.12.1 (`dab532f4`)** | **1,926 / 1,928** | **99.90%** | 单次独立全量运行（`k=1`，3 分 17 秒） |
| Moli | 1.1.17 | 1,795 / 1,928 | 93.10% | Lexbench 0.4.2 官方公开报告（`k=3`） |
| Lightpanda | 1.0.1 | 1,569 / 1,928 | 81.38% | Lexbench 0.4.2 官方公开报告（`k=3`） |
| Obscura | 0.2.4 | 1,161 / 1,928 | 60.22% | Lexbench 0.4.2 官方公开报告（`k=3`） |

- **17 / 18 个子集 100.00% 通过**：涵盖全部 14 套外部驱动/工具套件（Playwright 142/142、Puppeteer 143/143、Selenium 87/87、Chrome DevTools MCP 90/90、agent-browser 78/78、chromedp/rod/chromiumoxide/Ferrum/pydoll/cdp-use/Stagehand/chrome-remote-interface 各 92/92 等）以及全部 3 套 L2 语义套件（188/188）。
- **唯一未通过的 2 项**：要求 `Browser.getVersion().product` 包含 `"Chrome"`，Diting 诚实自报产品名（不伪装为 Chrome）。
- **重要边界**：竞品数据仅对应官方 0.4.2 报告所测版本，不代表其后续未测版本表现；且 Diting（`k=1`）与官方报告（`k=3`）运行次数不同，对外引用对比表时须保留此说明。

---

### 报告 2：`moli-wpt-compat` 1,311 项 WPT 兼容夹具集实测（`695f6df8`，2026-12-12）

> 范围说明：该夹具集包含 **1,311 项可执行用例**（`upstream` 866 项 + `ported` 445 项），是对标无头/Agent 引擎的核心 Web 平台子集，**并非**完整上游 WPT 仓库（数万个测试文件）。

- **实测成绩**：
  - **默认 15s 超时档**：**1,278 / 1,311（97.48%）**，33 个子套件 100% 满分。
  - **60s 超时档**：**1,280 / 1,311（97.64%）**，**34 个子套件 100% 满分**（2 项差值为内置多轮 4s `step_timeout` 负向等待的 WebMCP 跨域用例）。
  - **剔除第三方夹具硬编码与坐标假设（27 项）后的有效通过率**：**1,280 / 1,284（99.69%）**（60s 档）。
- **满分核心子套件一览**：
  - **AI Agent**：`upstream/webmcp`（60s 档 **71/71**；默认 15s 档 69/71）
  - **密码学与安全**：`upstream/WebCryptoAPI`（**205/205**，纯 Rust Ed448/X448 + AES-192）、`ported/crypto`（1/1）、`ported/content-security-policy`（3/3，含 Report-Only）、`upstream/content-security-policy`（1/1）
  - **HTML / DOM / CSS**：`upstream/html`（**139/139**）、`upstream/dom`（**66/66**）、`upstream/css`（**4/4**，CSS Properties & Values API）、`ported/html`（5/5）、`ported/domparsing`（1/1）、`ported/selection`（1/1）、`upstream/intersection-observer`（1/1）
  - **网络与通信**：`upstream/fetch`（**31/31**）、`upstream/xhr`（**15/15**）、`ported/websockets`（**12/12**）、`upstream/webmessaging`（**12/12**）、`ported/webmessaging`（7/7）、`ported/streams`（1/1）、`ported/encoding`（2/2）
  - **导航与 URL**：`ported/navigation`（**29/29**）、`upstream/url`（**17/17**）、`ported/location`（**16/16**）、`ported/history`（7/7）、`ported/url`（4/4）
  - **存储与文件**：`upstream/FileAPI`（**27/27**）、`upstream/webstorage`（**18/18**）、`ported/indexeddb`（**17/17**）、`ported/cookies`（5/5）、`ported/webstorage`（1/1）
  - **并发与性能**：`ported/sharedworker`（**12/12**）、`upstream/hr-time`（8/8）、`upstream/resource-timing`（1/1）、`ported/performance`（1/1）、`ported/harness`（3/3）
- **演进曲线（零回归连续推进）**：
  - Wave 7C 摸底收口：`899 / 1,311`（`68.57%`）
  - Wave 7D（WebMCP + Worker 隔离域）：`973 / 1,311`（`74.22%`）
  - Wave 7E-1（WebCryptoAPI 满分）：`1,038 / 1,311`（`79.18%`）
  - Wave 7E-2~7（FileAPI / HTML / Net / Nav / Workers / IDB）：`1,252 / 1,311`（`95.50%`）
  - Wave 7F（独立运行器入库 + CSP Report-Only + 20 项单点）：`1,273`（60s: `1,275`）
  - **Wave 7G（CSS Properties & Values 归一化 + 表单具名覆盖）**：**`1,278`（97.48%） / 60s 档 `1,280`（97.64%）**
- **剩余 31 项（60s 档）透明归因**：26 项第三方夹具硬编码（特定 boundary、Windows 平台头、`en-US`、`1920×1080`、占位空 PNG 等）、1 项夹具坐标假设、2 项上游 WPT 规范自相矛盾项（`known_fail`，与 WHATWG HTML `[Exposed=Window]` 冲突）、仅 2 项架构/底层绑定待演进项（Worker 同步死循环抢占式中断、`v8 152` 未导出 `MarkAsUndetectable` 的 `document.all`）。

---

### 报告 3：WebMCP（AI Agent 原生协议）全链路实测（`695f6df8`，2026-12-12）

- **能力覆盖**：默认开启，完整实现命令式 API（`document.modelContext` 工具注册/执行/取消与跨源隔离）、声明式表单工具（`toolname`/`tooldescription`、`SubmitEvent.agentInvoked`/`respondWith()`、`:tool-form-active`/`:tool-submit-active`）以及 CDP `WebMCP` 协议域（`enable`/`disable`/`invokeTool`/`cancelInvocation` + 4 类生命周期事件）。
- **实测结果**：`moli-wpt-compat` `upstream/webmcp` 71 项专项用例中，**默认 15s 档通过 69 / 71（97.18%）**，**60s 档通过 71 / 71（100.00%）**。

---

### 报告 4：CDP 65 组冒烟套件 & Playwright 接入实测

#### 4.1 `moli-cdp-smoke`（2026-12-11 `final12_cdp_smoke_65`）
- **65 组全量实测**：**61 / 65 通过**，0 timeout、0 panic。
- **未通过的 4 组（全部为非引擎/外部启动器或文件系统限制）**：
  - `protocol`：断言产品名包含 `Chrome/...`，Diting 按约定保留 `diting/...` 真实身份；
  - `web-security`：依赖 Moli 自管双模式启动器，不走外接 `--endpoint`；
  - `scrollbar-visibility`：测试脚本忽略 `--endpoint`（非 Moli 模式下直接拉起本机 `/Applications/Google Chrome.app`，Moli 模式下专测 `moli fetch --scrollbars` / `MOLI_SCROLLBARS` 私有 CLI 参数；引擎自身的滚动条布局、绘制与 `Emulation.setScrollbarsHidden` 已由 `scrollbar-layout` 9/9 全绿覆盖）；
  - `dom-input`：测试脚本在 macOS APFS 大小写不敏感目录下用 `upload.TXT` 覆盖了 `upload.txt`。
  - 剔除上述 4 组非引擎项后，**可运行引擎组通过率为 61 / 61（100.0%）**。
- **6 大核心攻坚组 100% 锁定通过（269 / 269 项检查，0 panic）**：`navigation-outcomes`（34/34）、`browser-semantics`（23/23）、`core`（35/35）、`chromium-cdp`（60/60）、`multi-page`（46/46）、`fetch-resource-dispatch`（71/71）。

#### 4.2 Playwright CDP 接入实测（`v0.13.0` 复测通过）
- 使用 Python `playwright`（无需下载 Chromium）通过 `connect_over_cdp("http://127.0.0.1:8089")` 接入 `diting/0.13.0`：
  - **默认 context（`browser.contexts[0]`）主流程 10 / 10 项全绿**（2026-12-03 实测并在 `v0.13.0` 复测通过：连接、开页、`goto`、`title`、CJK `set_content`、`fill`、`click`、`input_value`、截图、真实站点正文抓取与列表解析）。
  - **`browser.new_context()` 路径已打通**（2026-12-12 在 `v0.13.0` 实测通过：`Browser.setWindowBounds` 已实现，`browser.new_context(viewport=...)` → `new_page()` → `set_content` → `fill` → `click` → `input_value` → `screenshot` → `close()` 全绿）。

---

### 报告 5：WebMainBench 545 样本正文提取评测（无 LLM）

- **上游合入记录**：`opendatalab/WebMainBench` 已于 2026-12-02 合入 **PR #78（`feat(extractors): add DitingExtractor`）**。
- **三组精确口径（均为 `use_llm=False` 纯本地引擎提取，不混为一谈）**：

| 评测批次与口径 | 综合分（Overall） | 代码提取（`code_edit`） | 其他分项与延迟说明 |
| :--- | :---: | :---: | :--- |
| **PR #78 官方提交（`corrected-545`）** | **43.17%** | **90.43%**（`n=110`） | 2026-12-02 合入上游 `main` 的基准成绩 |
| **本地 `final5` 严格全量口径（含 `reference_error=0`）** | **44.62%** | **78.72%** | `text_edit` 60.34%、`formula_edit` 37.97%、`table_edit` 25.73%；`auto` 单页 **p50 12.3 ms**（纯 HTTP 档 545 页总耗时 3.13s） |
| **本地 `final5` 有效 GT 口径（排除 `reference_error`）** | **68.40%** | **93.43%**（`n=107`） | 底层为纯 Rust 零拷贝活 DOM 直出 Markdown（`diting_html2md` + Shadow DOM / `<iframe>` / CSS 可见性裁剪） |

---

### 报告 6：速度、内存与空载 CPU 功耗自测（对比 Headless Chrome）

> 说明：速度与内存为同等 20 个真实网页、同网络环境下的**团队自测数据**，按网络条件同时给出好网与弱网两组结果。

| 指标 | Diting（单二进制 Rust） | Headless Chrome | 对比说明 |
| :--- | :---: | :---: | :--- |
| **产出 Agent 可用文本 p50（好网络）** | **532 ms** | 4,053 ms | **快 7.6×**（自测） |
| **产出 Agent 可用文本 p50（弱网络）** | **2,192 ms** | 11,854 ms | **快 5.4×**（自测） |
| **冷启动速度** | 毫秒级 | 秒级 | **快 2.4×**（自测） |
| **内存占用** | 冷启动 **~25 MB** / 静态 **< 40 MB** / 重度 JS **~150 MB** | 重度 JS **~2 GB / 页** | 内存开销大幅降低 |
| **空载 CPU 占用**（`b0657c67` 实测） | 0 会话 **0.00%** / 1 空闲会话 **0.00%** / 5 空闲会话 **0.25%**（`ps %cpu = 0.0%`） | 多进程常驻后台开销 | 静默标签页零循环 GC |
| **分发形态** | **单二进制 ~108 MB** | 数百 MB + 系统库 / Docker | 零 Chromium、零 Docker |

---

### 报告 7：工程质量与自动化契约体系

- **CI 与测试规模**：`695f6df8` GitHub Actions CI **5/5 全绿**；全工作区 **3,000+ 单元与契约测试**（`diting_js` 1,079+、`diting-browser` 622+、`diting_css` 161+、`diting_dom` 99+）。
- **DOM 热路径微秒级契约**：Release 下单叶节点增删 ~3 µs、整棵子树增删 ~9.5 µs，受自动化性能契约保护。
- **五道静态门禁 + 零警告**：格式、R1–R4 分层架构 + 1,500 行单文件红线、RefCell 借用安全、WebPlatform 生成物新鲜度、资产台账，以及全工作区 `clippy -D warnings` 零警告。

---

## 三、核校后的多平台宣传文案库（可直接发布）

### 1. 主标题备选
- *Diting v0.13.0 发布：面向 AI Agent 的单二进制 Rust 信息引擎，WebMCP 默认开启、CDP 61/65 通过*
- *零 Chromium、单二进制：Diting 信息引擎 `moli-wpt-compat` 1,311 项夹具通过 97.64%（60s 档），空载 CPU 0.00%*
- *从网页到结构化信息：Diting v0.13.0 实测全公开（Lexbench 99.90% / WPT 夹具 60s 档 97.64% / WebMainBench 44.62% 严格全量・68.40% 有效 GT）*

### 2. 中文短文案（朋友圈 / 即刻 / 微博）
> **Diting v0.13.0** 来了——面向 AI Agent 的纯 Rust 单二进制**信息引擎**（~108 MB，零 Chromium，零 Docker，Apache-2.0）：
>
> - **Web 平台兼容（`moli-wpt-compat` 1,311 项夹具）**：默认 15s 档 **1,278 / 1,311（97.48%）**，60s 档 **1,280 / 1,311（97.64%）**，34 个核心子套件满分（HTML 139/139、WebCrypto 205/205、DOM 66/66、Fetch 31/31、FileAPI 27/27、IndexedDB 17/17…）
> - **原生 WebMCP 默认开启**：命令式 API + 声明式表单工具 + CDP `WebMCP` 域，专项夹具 60s 档 **71 / 71（100%）**（15s 档 69/71）
> - **CDP 生态接入**：65 组冒烟测试 **61 / 65 通过**（剔除 3 组非引擎差异后 61/62 = 98.4%，0 panic）；Playwright 直连默认 context 与 `browser.new_context()` 均已实测全绿
> - **Lexbench 0.4.2 生态兼容**（测于 `0.12.1`）：**1,926 / 1,928（99.90%，k=1）**；同基准官方 0.4.2 报告（k=3）中 Moli 93.10%、Lightpanda 81.38%、Obscura 60.22%
> - **WebMainBench 545 样本（无 LLM）**：已合入官方 PR #78（`corrected-545` 综合 43.17%、代码 90.43%）；本地最新复测严格全量综合 **44.62%**、有效 GT 综合 **68.40%**（代码 **93.43%**），单页 p50 **12.3 ms**
> - **效率与功耗（自测对比 Headless Chrome）**：产出文本快 **5.4×（弱网）~ 7.6×（好网）**，冷启动 **~25 MB**，空载标签页 **CPU 0.00%**
>
> 独立测试运行器已随仓开源，欢迎实测与 Star！

### 3. 英文短文案（X / Hacker News / Reddit）
> **Diting v0.13.0 — a single-binary Rust information engine built for AI agents (no Chromium, no Docker, Apache-2.0).**
>
> Reproducible benchmark & compatibility snapshot:
> - **`moli-wpt-compat` (1,311 WPT fixtures: 866 upstream + 445 ported, `695f6df8`)**: **1,278 / 1,311 (97.48%)** at 15s cap; **1,280 / 1,311 (97.64%)** at 60s cap — **34 sub-suites at 100%** (HTML 139/139, WebCrypto 205/205, DOM 66/66, Fetch 31/31, FileAPI 27/27, IndexedDB 17/17)
> - **Native WebMCP (enabled by default)**: imperative API + declarative form tools + CDP `WebMCP` domain — **71 / 71 (100%)** at 60s cap (69/71 at 15s cap)
> - **CDP smoke (`final12_cdp_smoke_65`)**: **61 / 65** passing (**61 / 62 = 98.4%** excluding 3 policy/env differences), 0 panics; Playwright attaches over CDP (both default context and `browser.new_context()` verified on `v0.13.0`)
> - **Lexbench 0.4.2 (`0.12.1` @ `dab532f4`)**: **1,926 / 1,928 (99.90%, k=1)** — 17/18 subsets at 100% (vs official 0.4.2 report `k=3`: Moli 1.1.17 93.10%, Lightpanda 1.0.1 81.38%, Obscura 0.2.4 60.22%)
> - **WebMainBench (545 pages, `use_llm=False`)**: merged upstream (#78, `corrected-545`: 43.17% overall, 90.43% `code_edit`); latest local run: **44.62%** strict overall / **68.40%** valid-GT overall (**93.43%** `code_edit`, n=107), p50 **12.3 ms/page**
> - **Efficiency (internal benchmark vs headless Chrome)**: **5.4× (slow net) – 7.6× (good net)** faster to agent-usable text, **~25 MB** cold start, **0.00% idle CPU**, one ~108 MB binary

### 4. 公众号 / 技术长文结构与 4 张配图建议
1. **痛点开篇**：AI Agent 获取与操作网页信息，为什么常被笨重的 Chromium 运行时拖垮？（2GB/页内存、高延迟、Docker 臃肿、像素点击脆弱）
2. **亮成绩单（核心数字卡）**：定位 **Diting 信息引擎**，一次给出 Lexbench 0.4.2 99.90%（`0.12.1`, k=1）+ `moli-wpt-compat` 1,311 项夹具 97.48%（15s 档）/ 97.64%（60s 档）+ WebMCP 71/71（60s 档）+ CDP 61/65 + WebMainBench 严格全量 44.62% / 有效 GT 68.40% + 自测提速 5.4×~7.6× & 空载 CPU 0.00%。
3. **四张必配图表**：
   - **图 1（横评柱状图）**：Lexbench 0.4.2 四引擎对照（Diting 99.90% k=1 vs 官方 0.4.2 报告 k=3：Moli 93.10%、Lightpanda 81.38%、Obscura 60.22%）。
   - **图 2（演进折线图 + 徽章墙）**：`moli-wpt-compat` 1,311 项夹具从 68.57% → 97.64%（60s 档）的 6 阶段推进曲线，配 34 个满分核心子套件徽章墙。
   - **图 3（效率与功耗对比卡）**：自测对比 Headless Chrome——好网 532ms vs 4,053ms（7.6×）、弱网 2,192ms vs 11,854ms（5.4×）、重度 JS 内存 ~150MB vs ~2GB/页、空载 CPU 0.00%。
   - **图 4（实操接入动图）**：一行 `connect_over_cdp` 零 Chromium 接入 Playwright（支持默认 context 与 `new_context()`）+ WebMCP 表单自动映射为 Agent 工具演示。
4. **坦诚收尾**：透明公开剩余 31 项未过夹具的归因、仓内一键复现命令与 Apache-2.0 仓库链接。

---

## 四、对外发稿口径红线（发稿前必核对）

1. **身份定位**：统一称 **“Diting 信息引擎”**，不称“浏览器”或“Chrome / Playwright 替代品”；始终坚持 **引擎优先、本地/自托管、单二进制**，不宣传托管云平台、多租户 SaaS、代理服务或公开脚本市场。
2. **禁止过度概括**：
   - WPT 必须写明 **`moli-wpt-compat` 1,311 项夹具集**，禁止写成“完整上游 WPT”。
   - Lexbench 对比必须带 **“竞品来自官方 0.4.2 报告（k=3）、仅对应所测版本，Diting 为单次运行（k=1）”**，不使用“断层第一”等绝对化措辞。
   - WebMainBench 必须同时交代**综合分**与口径（PR #78 `corrected-545` / 本地严格全量 / 本地有效 GT），不用代码单项覆盖综合分，也不做未核实同口径的竞品单项对比。
   - 速度对比必须注明**自测**，并同时给出弱网（5.4×）与好网（7.6×）。
   - Playwright 接入实测已覆盖默认 context 与 `browser.new_context()`（`v0.13.0` 实测通过），对外宣传时仍建议注明基于 CDP 兼容层接入、不承诺像素级等同 Chrome 渲染。
3. **一键复现命令**：
   ```sh
   cargo build --release -p diting-browser --features stealth,screenshot --bin diting
   cargo build --release --manifest-path tools/diting-wpt-runner/Cargo.toml
   target/release/diting-wpt-runner --binary target/release/diting --out /tmp/wpt_run --jobs 4 --recycle-every 50
   ```
