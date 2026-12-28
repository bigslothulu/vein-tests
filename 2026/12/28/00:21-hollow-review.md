# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 00:21 EST)

**Status:** PASS (gameplay) — 120 FPS target not met end-to-end (raw rAF numbers are inflated by sub-ms bursts)
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (game) + 1 Harness/Perf item (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.4 THE ROSE-GLASS CRUCIBLE` (WASM ETag `e5c8c569…`, JS ETag `a69c940a…`, unchanged since 23:06 EST)
- **Recording Start (ET):** 2026-12-28 00:21 EST
- **Active Gameplay Duration:** 480.3 s (~8.0 min; MP4 496.6 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 105,316 rAF frames)
- `avgFps` (raw): **219.25** (`avgFrameMs`: **4.56 ms**)
- `p50FrameMs`: **0.8 ms** · `p95`: **8.4 ms** · `p99`: **172.2 ms** · `max`: **582.8 ms** · `p1LowFps`: 5.81
- **90 FPS budget (`≤11.11 ms`):** **97.83%** of raw frames
- **120 FPS budget (`≤8.33 ms`):** **94.93%** of raw frames
- **Burst inflation:** 56,834 of 105,316 deltas are `<1 ms`; **burst-merged effective FPS** (frames ≥4 ms only): **~54.1**
- **Stalls:** **1,068 >100 ms**, 183 >250 ms
- Big change from 3.6.3 (22:19 EST: 86.94 raw FPS, 61.01% ≤8.33 ms). The raw numbers clear 120 FPS, but the stall-and-burst pattern means the delivered frame rate is still well under 120. This matches the 23:06 EST check.

## Gameplay Coverage
- Title (`HOLLOW VEIN 3.6.4`) was clean; Enter started the game, and gameplay was confirmed at `00:10` (`MOSS SHRINE`, HP 5/5).
- **Rooms (7 unique, ~28 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOSS RELIQUARY`, `MOLTEN SPAN`, `CHAIN FOUNDRY`.
- **Deaths:** 3 (`03:56` and `04:45` in `MOLTEN SPAN`, `06:16` in `CHAIN FOUNDRY`); `R` respawn worked every time.
- **NPCs / events:** `ARCHIVIST SCRIBE` and `BLIND BELL-FOUNDER` dialogue (`00:26`, `00:30`), `A RELIQUARY OPENS` (`03:50`), `THE BELL OPENS A SIGHTLINE` (`05:06`). No boss this run.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`.
- **Menus/modals:** Enter at `00:33` did not open the shrine loadout, so the loadout was not tested; F3 test (`00:36–00:41`) was fine; Pause (`07:30–07:32`) and Map `CARTOGRAPHER'S PARCHMENT` (`07:35–07:39`) opened and closed cleanly.

## Visual verification
- The upper-center banners stayed clear of the bell ring at `00:47`, `00:55`, `03:50`, `05:02`, and `06:14`. No banner was visible at `02:00`. The previously reported banner/ring overlap did not reproduce.

## Issues

### 1. Sub-ms rAF bursts and 1,068 >100 ms stalls under uncapped flags — Needs Design Review (Harness/Perf)
1. **Summary & Severity:** The raw rAF average (219 FPS) is inflated by `<1 ms` callbacks that come between ~100–580 ms stalls, so effective delivery is ~54 FPS — Needs Design Review (possibly a SwiftShader/headless uncap artifact, so it can't be called a game regression with confidence).
2. **Build:** `3.6.4`.
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record 8 min of gameplay.
4. **Expected vs. Actual:** Expected a steady ≤8.33 ms per frame for 120 FPS. Actual: p99 172.2 ms, 1,068 stalls over 100 ms, ~54 effective FPS.
5. **Evidence:** `telemetry.json` (`frameDeltasMsGameplay`, `stallsOver100ms`) and `00:21-hollow.mp4`.
