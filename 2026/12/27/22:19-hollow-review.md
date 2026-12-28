# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-27 22:19 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 1 Minor (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.3 THE ROSE-GLASS CRUCIBLE` (WASM ETag `7c635803…`, unchanged from 20:52 EST)
- **Recording Start (ET):** 2026-12-27 22:19 EST
- **Active Gameplay Duration:** 482.3 s (~8.0 min; MP4 504.0 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 console errors, 0 page errors, 0 failed requests, 0 WebGL context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 41,932 rAF frames)
- `avgFps`: **86.94** (`avgFrameMs`: **11.50 ms**)
- `p50FrameMs`: **2.6 ms** (skewed by post-stall `<1 ms` rAF bursts)
- `p95FrameMs`: **26.7 ms** · `p99FrameMs`: **38.5 ms** · `maxFrameMs`: **1437.7 ms** · `p1LowFps`: 25.97
- **90 FPS budget (`≤11.11 ms`):** **78.73%** of frames
- **120 FPS budget (`≤8.33 ms`):** **61.01%** of frames
- **Stalls:** 355 >100 ms, **352 >250 ms** (same periodic pattern as 20:52 under uncapped flags)
- In-game F3 overlay at `00:52`: `FPS 95.7`, `FRAME 11.50 ms`.

## Gameplay Coverage
- Title menu (`DESCEND` / `LEFT RIGHT CHOOSE · DOWN FRAIL · ENTER START`) rendered `00:01–00:11`; Enter started the game, and gameplay was confirmed at `00:12` (`MOSS SHRINE`, HP 5/5).
- **Rooms visited (8 unique):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOSS RELIQUARY`, `MOLTEN SPAN`, `CHAIN FOUNDRY`, `ROOT CROSSING` (~25 transitions).
- **Deaths:** 4 (`THE VEIL CLOSES` at `03:00`, `03:47`, `06:02`, `07:28`), mostly from the fast blue projectile right after entering `MOLTEN SPAN`; `R` respawn worked after every death; the respawn at `03:06–03:09` took two presses.
- **Forms seen:** `VEIN NEEDLE`, `CENSER GREATBLADE`.
- **Menus/modals:** shrine test and F3 debug overlay (`00:49–00:59`) were fine; Pause (`07:34–07:38`) and Map `CARTOGRAPHER'S PARCHMENT` (`07:41–07:51`) opened and closed cleanly.

## Issues

### 1. Centered room/form banner overlaps the upper-center bell ring — Minor (still present since 20:26)
1. **Summary & Severity:** The bordered center banner (room name or form name) draws on top of the yellow bell ring — Minor.
2. **Build:** `3.6.3 THE ROSE-GLASS CRUCIBLE`.
3. **Steps to Reproduce:**
   1. Enter `LANTERN WELL` from `SPORE GALLERY`, or switch forms with `Q` in `CISTERN OF THE DROWNED CHOIR` / `SPORE GALLERY`.
   2. Watch the upper-center banner as it appears.
4. **Expected vs. Actual:** Expected the banner to sit clear of the bell ring. Actual: `LANTERN WELL` (`01:06`), `CENSER GREATBLADE` (`01:21`, `08:09`) and `CATHEDRAL GLASS` (`01:58`) banners cross the bell ring.
5. **Evidence:** Checked on frames pulled from `22:19-hollow.mp4` at `01:06`, `01:21`, `01:58`, `08:09`.

### 2. Periodic rAF stalls under `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 352 rAF stalls over 250 ms, with held video frames, under the uncapped flags on SwiftShader — Needs Design Review (most likely a Chromium/SwiftShader artifact, not a game regression).
2. **Build:** `3.6.3` (same WASM ETag had 0 stalls at 20:26 under the default 60 Hz cap).
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record gameplay.
4. **Expected vs. Actual:** Expected steady frames above 60 FPS. Actual: a ~0.5 s stall roughly every 1.2 s, followed by bursts of `<1 ms` rAF frames (p95 26.7 ms, max 1437.7 ms).
5. **Evidence:** `telemetry.json` (`stallsOver250ms`) and `22:19-hollow.mp4`.
