# Upstream WPT Tier-A 47-Suite Report (`v0.16.0` — Historical Snapshot)

> **Superseded:** See the latest [`v0.18.4` Upstream WPT Tier-A 47-Suite Report](Upstream-WPT-Tier-A-v0.18.4) (**8,949 / 10,167 = 88.02%**, 9 suites at 100%, 29 suites >= 90%, 18m38s) or the live scorecard at [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).

![Diting v0.16.0 official upstream WPT Tier-A 47-suite progression from 43.97% to 81.20%](https://raw.githubusercontent.com/yinnho/diting/main/web/charts/fig4-wpt-tier-a-evolution-en.png)

> **Scope disclosure:** This report measures **47 curated Tier-A core web-platform suites (`10,167` executable testharness cases from unmodified upstream `web-platform-tests/wpt @ 006e026e82`, with `1,757` non-testharness files excluded: 801 reftests, 273 crashtests, 485 print/ref, 81 manual/visual, 117 non-testharness)**. It is **not** the full multi-ten-thousand-file upstream WPT repository, and it shows Diting's own single-run verification rather than a competitor ranking. Interactive filterable version: [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).

## Headline single-run numbers (`v0.16.0`, measured on `5c113cca`, 0-regression polish `34410c5b`)

- **All 47 suites:** **8,256 / 10,167 cases (81.20%)**, **1,449,414 / 1,465,330 subtests (98.91%)** — **+3,794 cases** vs. initial 43.97% baseline and **+897 cases (+8.82 pp)** vs. `v0.15.0` (wall time `34m00s`, 0 retries, 0 custom exclusions; 6 cross-track regressions audited and verified 6/6 PASS solo in `34410c5b`).
- **Non-`encoding` 46 suites:** **6,962 / 8,855 cases (78.62%)**, **297,817 / 313,602 subtests (94.97%)**.
- **6 suites at 100.0% cases & 100.0% subtests:** `WebCryptoAPI` (**338 / 338 · 70,992 / 70,992 subtests**), `user-timing` (59/59), `html/webappapis/timers` (27/27), `urlpattern` (10/10), `html/webappapis/structured-clone` (3/3), `html/webappapis/atob` (2/2).
- **13 suites >= 90%** · **28 suites >= 80%**.

## Major climbs in `v0.16.0` (vs. `v0.15.0`)

| Suite | `v0.15.0` | `v0.16.0` | Delta | Pass Rate | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| `websockets` | 413 / 751 | **561 / 751** | **+148** | **74.7%** | RFC 8441 HTTP/2 Extended CONNECT + close codes |
| `content-security-policy` | 623 / 951 | **769 / 951** | **+146** | **80.9%** | CSP3 nonces, strict-dynamic, frame-ancestors, reporting |
| `html/semantics/scripting-1` | 351 / 611 | **441 / 611** | **+90** | **72.2%** | ES Modules, import maps, dynamic script execution |
| `dom` | 576 / 821 | **656 / 821** | **+80** | **79.9%** | WICG Observable (`52/55`), `moveBefore`, Ranges/Events |
| `WebCryptoAPI` | 263 / 338 | **338 / 338** | **+75** | **100.0%** | 3,308 lines pure Rust: SHA-3/KMAC, ChaCha20-Poly1305, AES-OCB, Argon2, ML-KEM, ML-DSA |
| `trusted-types` | 153 / 240 | **209 / 240** | **+56** | **87.1%** | Default policy, sinks, Worker/Worklet enforcement |
| `streams` | 107 / 157 | **141 / 157** | **+34** | **89.8%** | BYOB/piping/tee & backpressure compliance |
| `css/cssom` | 172 / 269 | **205 / 269** | **+33** | **76.2%** | Serialization, rules, shorthand parity |
| `intersection-observer` | 84 / 164 | **115 / 164** | **+31** | **70.1%** | Root margin, cross-document/iframe geometry |
| `subresource-integrity` | 8 / 39 | **36 / 39** | **+28** | **92.3%** | Full SRI hash + CORS integrity enforcement |
| `css/selectors` | 224 / 298 | **244 / 298** | **+20** | **81.9%** | Pseudo-classes & specificity edge cases |
| `html/semantics/forms` | 337 / 520 | **356 / 520** | **+19** | **68.5%** | Constraint validation, radio groups, form resets |
| `selection` | 101 / 146 | **119 / 146** | **+18** | **81.5%** | Live range/selection boundary updates |
| `css/cssom-view` | 130 / 234 | **148 / 234** | **+18** | **63.2%** | Scroll geometry & viewport offsets |

## Full 47-suite breakdown

See the complete live table in [`tools/diting-wpt-runner/SCORECARD.md`](https://github.com/yinnho/diting/blob/main/tools/diting-wpt-runner/SCORECARD.md) or explore interactively at [diting.aginx.net/wpt.html](https://diting.aginx.net/wpt.html).

## Reproduce locally

```bash
cargo build --release -p diting-browser --features stealth,screenshot
cargo build --release --manifest-path tools/diting-wpt-runner/Cargo.toml
./tools/diting-wpt-runner/checkout_upstream_wpt.sh /tmp/wpt_upstream
tools/diting-wpt-runner/target/release/diting-wpt-runner \
  --binary ./target/release/diting \
  --upstream-wpt /tmp/wpt_upstream \
  --jobs 8 --recycle-every 80 \
  --out /tmp/wpt_v0160_report
```

Engineering walkthrough: [Hitting 100% WPT WebCryptoAPI and 4× Faster DOM Mutations](https://diting.aginx.net/blog/v0160-en.html).
