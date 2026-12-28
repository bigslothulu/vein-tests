# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-27 20:43 EST)

**Status:** PASS (game build unchanged; uncapped-rAF harness stall noted as Needs Design Review / harness artifact)  
**Bugs Found:** 0 Critical / 0 Major / 1 Minor (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** `V11.2.1 THE QUILL OF SERAPHIM` (WASM ETag `a070406f…`, unchanged from 20:17 EST)
- **Seed:** `72ZLBN58`
- **Recording Start (ET):** 2026-12-27 20:43 EST
- **Active Gameplay Duration:** 481.8 s (~8.0 min; MP4 505.1 s)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 console errors, 0 page errors, 0 failed requests, 0 WebGL context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry
- **5-second title-screen probe (no video capture):** 95.51 avg FPS, median delta 9.2 ms (95.8% <15 ms), 1 gap ~549 ms.
- **Active gameplay (44,569 rAF frames over 481.79 s):**
  - `avgFps`: **92.51** (`avgFrameMs`: **10.81 ms**)
  - `p50FrameMs`: **2.3 ms** (`p50Fps`: 434.78 — skewed by post-stall `<1 ms` rAF bursts)
  - `p95FrameMs`: **14.8 ms**
  - `p99FrameMs`: **121.5 ms** (`p1LowFps`: 8.23)
  - `maxFrameMs`: **1312.8 ms**
  - **90 FPS budget (`≤11.11 ms`):** 82.19% of frames
  - **120 FPS budget (`≤8.33 ms`):** 58.75% of frames
  - **Stalls:** 505 >100 ms, **373 >250 ms** (median 527 ms, ~every 1.24 s, totaling 42.6% of gameplay). Merging `<4 ms` bursts yields ~51.5 effective frames/sec.

## Gameplay Coverage
- **Rooms visited (4 unique, 18 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL`.
- **Deaths:** 5 (`FALLEN` screens rendered cleanly at `02:11`, `03:20`, `07:50`, `08:21`).
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Menus:** Map (`00:44–00:51`, `07:37–07:44`) and Pause (`00:57–01:05`, `07:46–07:47`) opened and closed cleanly.

## Issues

### 1. Overlapping `SPIKE VEIN` labels in `DROWNED CLOISTER` — Minor (unchanged from 20:17)
1. **Summary & Severity:** Overlapping `SPIKE VEIN` labels in bottom-left of `DROWNED CLOISTER` — Minor.
2. **Build / Seed:** `V11.2.1` / `72ZLBN58`.
3. **Steps to Reproduce:**
   1. Start a run and traverse into `DROWNED CLOISTER`.
   2. Observe the bottom-left hazard label area during combat/traversal (`06:15` in `20:43-seraph.mp4`).
4. **Expected vs. Actual:** Expected single legible `SPIKE VEIN` label. Actual: two `SPIKE VEIN` labels render overlapping in the bottom-left (`SPIKEVEIN IN`).
5. **Evidence:** Verified directly on extracted frame at `06:15` of `20:43-seraph.mp4`.

### 2. Periodic ~527 ms rAF stalls under `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 373 periodic ~0.5 s rAF stalls and held video frames under uncapped-rAF flags on SwiftShader — Needs Design Review (likely Chromium/SwiftShader uncap artifact, not a game regression).
2. **Build / Seed:** `V11.2.1` / `72ZLBN58` (identical WASM ETag had 0 stalls at 20:17 under default 60 Hz cap; a blank animated 2D canvas also stalled for 5 s under the same flags).
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record gameplay.
4. **Expected vs. Actual:** Expected smooth >60 FPS frames. Actual: ~527 ms stall roughly every 1.24 s followed by `<1 ms` rAF bursts.
5. **Evidence:** `20:43-seraph.mp4` (`05:14–05:17`, `05:21–05:24`, `06:42–06:45`, `06:56–06:59`) and `telemetry.json`.
