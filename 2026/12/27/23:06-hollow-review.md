# Hollow Vein QA Playtest Review — 2026-12-27 23:06 ET

**Top-line status:** FAIL on 120+ FPS end-to-end claim | Gameplay QA: **PASS** — **0 Critical / 0 Major / 0 Minor** (+ 1 Needs Design Review)

## Build
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Title:** `3.6.4 THE ROSE-GLASS CRUCIBLE`
- **WASM (`cavern_bg.wasm`):** ETag `W/"e5c8c5693664b22ec10da3124261642b"` (Last-Modified `2026-12-28 04:02:26 GMT` / `2026-12-27 23:02 ET`)
- **JS (`cavern.js`):** ETag `W/"a69c940a258bc7d535493503567ade81"` (Last-Modified `2026-12-28 04:02:26 GMT` / `2026-12-27 23:02 ET`)
- **Harness:** Chromium/SwiftShader `960×540`, `--disable-frame-rate-limit --disable-gpu-vsync`
- **Video:** `2026/12/27/23:06-hollow.mp4` (`412.48 s`, `4,624,392` bytes, CRF 26)

## Independent Uncapped-FPS Verification (120+ FPS / `≤8.33 ms/frame` Target)

### Pass 1: Clean No-Video Uncapped Benchmark (23:03–23:05 ET, 73.71 s across room windows)
- **Raw rAF:** `226.64 FPS` (`4.41 ms` avg; p50 `0.9` / p95 `8.4` / p99 `17.5` / max `418.9 ms`)
- **Budget share (raw callbacks):** `98.08% ≤11.11 ms` (90 FPS), `94.98% ≤8.33 ms` (120 FPS)
- **Burst inflation:** `8,540` deltas `<1 ms` (~51% of callbacks); in-game `window.__GAME_DEBUG__.getState().fps` averaged `692.41` (p50 `555.2`). Merging `<4 ms` bursts yields **61.11 FPS effective**.
- **Stalls (no video):** `156` stalls `>100 ms` / `18` `>250 ms` (median `>250 ms` stall: `264.2 ms`), occurring every `~465 ms` and consuming **46.3% of wall time**. `drawMs` is bimodal (median `5.2 ms`, `116/326` polls `>100 ms`, `200–285 ms`).

| Room (actual sampled) | Time | Raw FPS | Burst-merged FPS | `drawMs` p50 / p95 / max | `≤8.33 ms` | Stalls >100 / >250 ms |
|---|---:|---:|---:|---|---:|---|
| MOSS SHRINE | 28.58 s | 213.33 | 64.81 | 5.8 / 266.1 / 413.4 ms | 93.49% | 58 / 12 |
| SPORE GALLERY | 12.15 s | 262.11 | 59.76 | 3.9 / 207.2 / 224.5 ms | 96.86% | 24 / 0 |
| ROOT CROSSING | 4.60 s | 241.16 | 63.01 | 3.6 / 213.0 / 213.0 ms | 97.48% | 10 / 0 |
| LANTERN WELL | 14.25 s | 234.95 | 67.14 | 4.1 / 257.5 / 260.1 ms | 96.92% | 30 / 0 |
| CISTERN OF THE DROWNED CHOIR | 19.99 s | 214.97 | 50.62 | 8.7 / 268.7 / 326.2 ms | 93.86% | 47 / 6 |
| MOLTEN SPAN | 3.01 s | 254.94 | 51.52 | 6.2 / 210.2 / 210.2 ms | 97.26% | 7 / 0 |

### Pass 2: Full Recorded Uncapped Playtest (23:06 ET, 397.6 s active gameplay)
- **Raw rAF:** `234.82 FPS` (`4.26 ms` avg; p50 `0.9` / p95 `7.8` / p99 `21.3` / max `475.9 ms`)
- **Budget share (raw callbacks):** `98.09% ≤11.11 ms`, `96.01% ≤8.33 ms`, `98.82% ≤16.67 ms`
- **Burst inflation:** `47,553 / 93,362` deltas `<1 ms`; **burst-merged effective FPS: `53.40`**.
- **Stalls:** `884` stalls `>100 ms` / `85` `>250 ms` (median `201 ms` / `297.4 ms`), every `~444 ms`, **46.79% of wall time**.

| Room | Time | Raw FPS | Burst-merged FPS | p95 / p99 / max ms | `≤8.33 ms` | Stalls >100 / >250 ms |
|---|---:|---:|---:|---|---:|---|
| MOSS SHRINE | 39.8 s | 238.26 | 49.73 | 8.0 / 25.0 / 380.2 | 95.59% | 90 / 6 |
| SPORE GALLERY | 20.1 s | 266.47 | 62.92 | 7.4 / 14.9 / 232.3 | 97.31% | 41 / 0 |
| LANTERN WELL | 115.4 s | 230.72 | 61.38 | 7.4 / 19.4 / 317.4 | 96.47% | 252 / 8 |
| CISTERN OF THE DROWNED CHOIR | 102.1 s | 214.40 | 46.18 | 8.6 / 184.0 / 403.7 | 94.52% | 249 / 50 |
| CISTERN (dead) | 6.0 s | 141.02 | 36.17 | 14.4 / 349.7 / 395.6 | 88.77% | 10 / 9 |
| ROOT CROSSING | 48.4 s | 238.43 | 49.13 | 7.6 / 20.0 / 474.4 | 95.90% | 107 / 11 |
| DASH CHASM | 62.2 s | 270.36 | 55.01 | 7.0 / 14.9 / 219.7 | 97.74% | 128 / 0 |

## Gameplay Coverage & Stability
- **Rooms visited (6):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `ROOT CROSSING`, `DASH CHASM`.
- **Deaths:** 1 (`CISTERN`, ~`04:10`); `Tab` while dead kept death screen intact, `R` respawned cleanly.
- **Menus:** Pause (`06:03`) and `CARTOGRAPHER'S PARCHMENT` map (`06:06`) opened and closed cleanly.
- **Errors:** 0 console errors, 0 page errors, 0 failed network requests, 0 HTTP errors, 0 WebGL context losses (1 benign `"No available adapters."` WebGPU warning).
- **Visual verification:** Video reviewed end-to-end and frames inspected (`title_5s.png`, `lantern_top_stack.png`, `f_292s.png`). Previously reported `LANTERN WELL` bell-ring banner overlap did not reproduce on 3.6.4; `DASH CHASM` banner also sits cleanly above the bell ring.

## Issues & Needs Design Review

### 1. Periodic ~200 ms rAF / `drawMs` Stalls Under Uncapped Flags — **Needs Design Review**
1. **Summary & Severity:** Needs Design Review (likely Chromium/SwiftShader uncapped-mode artifact, but cannot rule out game-side GPU flush/stall without hardware GPU test).
2. **Build:** Hollow Vein `3.6.4 THE ROSE-GLASS CRUCIBLE`, WASM ETag `e5c8c5693664b22ec10da3124261642b`.
3. **Steps to reproduce:**
   1. Launch Chromium with `--disable-frame-rate-limit --disable-gpu-vsync` on SwiftShader (`960×540`), with or without `recordVideo`.
   2. Enter gameplay in `MOSS SHRINE` and traverse rooms for 60+ seconds while logging `requestAnimationFrame` deltas and `window.__GAME_DEBUG__.getState()`.
4. **Expected vs. Actual:** Expected steady frame pacing `≤8.33 ms` (120 FPS). Actual shows a `>100 ms` stall every `~444–465 ms` (taking ~46% of wall time) followed by `<1 ms` callback bursts, yielding `53–61` effective burst-merged FPS.
5. **Evidence:** `/workspace/vein-qa/2026-12-27-2301/benchmark-novideo.json` and `/workspace/vein-qa/2026-12-27-2301/hollow-vein/telemetry.json`.
