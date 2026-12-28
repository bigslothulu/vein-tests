# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 02:27 EST)

**Status:** PASS (gameplay) — 120 FPS target not met end-to-end (raw rAF numbers are inflated by sub-ms bursts)
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (game) + 1 Harness/Perf item (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.4 THE ROSE-GLASS CRUCIBLE` (WASM ETag `e5c8c569…`, JS ETag `a69c940a…`, unchanged since 23:06 EST)
- **Recording Start (ET):** 2026-12-28 02:27 EST
- **Active Gameplay Duration:** 483.8 s (~8.1 min; MP4 499.9 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 106,806 rAF frames)
- `avgFps` (raw): **220.75** (`avgFrameMs`: **4.53 ms**)
- `p50`: **0.8 ms** · `p95`: **8.3 ms** · `p99`: **175.1 ms** · `max`: **522.9 ms** · `p1LowFps`: 5.71
- **90 FPS budget (`≤11.11 ms`):** **97.75%** of raw frames
- **120 FPS budget (`≤8.33 ms`):** **95.03%** of raw frames
- **Burst inflation:** 58,697 of 106,806 deltas are `<1 ms`; **burst-merged effective FPS** (frames ≥4 ms only): **~51.5**
- **Stalls:** **1,126 >100 ms**, 154 >250 ms

## Gameplay Coverage
- Title was clean; Enter started the game, and gameplay was confirmed at `00:09` (`MOSS SHRINE`, HP 5/5).
- **Rooms (7 unique, ~17 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOSS RELIQUARY`, `MOLTEN SPAN`, `CHAIN FOUNDRY`.
- **Deaths:** 1 (pit fall in `CHAIN FOUNDRY`, `THE VEIL CLOSES` at `04:00`); `R` respawn worked.
- **NPCs / events:** `ARCHIVIST SCRIBE`, `BLIND BELL-FOUNDER`, `HOLLOW PILGRIM`; `INK PURIFIED` (`01:05`), `A RELIQUARY OPENS` (`03:46`), `SLUICE FLOODS` (`05:25`). Tether swing in `CISTERN` (`07:10–07:12`) rendered correctly. No boss this run.
- **Menus/modals:** Enter at `00:33` did not open the shrine loadout, so the loadout was not tested; F3 test (`00:36–00:41`) was fine; Pause (`07:28–07:29`, legend legible) and Map `CARTOGRAPHER'S PARCHMENT` (`07:32–07:37`) opened and closed cleanly.

## Visual verification
- The `LANTERN WELL` (`00:47`) and `A RELIQUARY OPENS` (`03:46`) banners stayed clear of the bell ring. The previously reported banner/ring overlap did not reproduce.

## Issues

### 1. Sub-ms rAF bursts and 1,126 >100 ms stalls under uncapped flags — Needs Design Review (Harness/Perf)
1. **Summary & Severity:** The raw 220 FPS average is inflated by `<1 ms` callbacks that come between ~100–520 ms stalls, so effective delivery is ~51 FPS — Needs Design Review (possibly a SwiftShader/headless artifact).
2. **Build:** `3.6.4`.
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record 8 min of gameplay.
4. **Expected vs. Actual:** Expected a steady ≤8.33 ms per frame. Actual: p99 175.1 ms, 1,126 stalls over 100 ms, ~51 effective FPS.
5. **Evidence:** `telemetry.json` and `02:27-hollow.mp4`.
