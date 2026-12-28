# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-27 20:52 EST)

**Status:** PASS (game build unchanged; uncapped-rAF harness stall noted as Needs Design Review / harness artifact)  
**Bugs Found:** 0 Critical / 0 Major / 1 Minor (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.3 THE ROSE-GLASS CRUCIBLE` (WASM ETag `7c635803…`, unchanged from 20:26 EST)
- **Recording Start (ET):** 2026-12-27 20:52 EST
- **Active Gameplay Duration:** 480.6 s (~8.0 min; MP4 503.8 s)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 console errors, 0 page errors, 0 failed requests, 0 WebGL context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry
- **5-second title-screen probe (no video capture):** 101.65 avg FPS, median delta 9.0 ms (94.1% <15 ms), 1 gap ~525 ms.
- **Active gameplay (39,598 rAF frames over 480.56 s):**
  - `avgFps`: **82.40** (`avgFrameMs`: **12.14 ms**)
  - `p50FrameMs`: **2.0 ms** (`p50Fps`: 500 — skewed by post-stall `<1 ms` rAF bursts)
  - `p95FrameMs`: **27.5 ms**
  - `p99FrameMs`: **53.4 ms** (`p1LowFps`: 18.73)
  - `maxFrameMs`: **1621.3 ms**
  - **90 FPS budget (`≤11.11 ms`):** 76.96% of frames
  - **120 FPS budget (`≤8.33 ms`):** 64.22% of frames
  - **Stalls:** 369 >100 ms, **369 >250 ms** (median 564 ms, ~every 1.23 s, totaling 47.6% of gameplay). Merging `<4 ms` bursts yields ~41.5 effective frames/sec.

## Gameplay Coverage
- **Rooms visited (6 unique, 24 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`, `MOSS RELIQUARY`.
- **Deaths:** 4 (`THE VEIL CLOSES / R TO RISE AGAIN` rendered cleanly at `02:52`, `03:15`, `07:15`).
- **Progress:** Soul 0 → 34; forms seen: `VEIN NEEDLE`, `CENSER GREATBLADE`.

## Issues

### 1. Centered room/bell banner overlaps upper-center bell ring in `LANTERN WELL` — Minor (unchanged from 20:26)
1. **Summary & Severity:** Centered room/bell banner overlaps the yellow bell ring in `LANTERN WELL` — Minor.
2. **Build:** `3.6.3 THE ROSE-GLASS CRUCIBLE`.
3. **Steps to Reproduce:**
   1. Enter `LANTERN WELL` from `MOSS SHRINE` / `SPORE GALLERY`.
   2. Observe the upper-center banner box as it appears (`01:14` in `20:52-hollow.mp4`).
4. **Expected vs. Actual:** Expected banner positioned clear of the bell ring/beam. Actual: the bordered `LANTERN WELL` / bell banner intersects the circular bell ring and beams in upper-center.
5. **Evidence:** Verified directly on extracted frame at `01:14` of `20:52-hollow.mp4`.

### 2. Periodic ~564 ms rAF stalls & dropped inputs under `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 369 periodic ~0.56 s rAF stalls, held video frames, and likely dropped inputs (late `Tab` map press at `07:41`, double-`R` respawns at `03:01`/`03:18`/`07:16`) under uncapped-rAF flags on SwiftShader — Needs Design Review (likely Chromium/SwiftShader uncap artifact, not a game regression).
2. **Build:** `3.6.3` (identical WASM ETag had 0 stalls and clean `Tab` map toggle at 20:26 under default 60 Hz cap).
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record gameplay.
4. **Expected vs. Actual:** Expected smooth >60 FPS frames and responsive input. Actual: ~564 ms stall roughly every 1.23 s followed by `<1 ms` rAF bursts.
5. **Evidence:** `20:52-hollow.mp4` (`00:54–00:57`, `00:58–01:01`, `01:02–01:05`) and `telemetry.json`.
