# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 16:13 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Needs Design Review:** 1
**Performance:** 90 FPS and 120 FPS targets met with large headroom (779.75 FPS avg, 99.98% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** https://seraph-vein.apps.grok.bot
- **Build:** V11.10.0 THE QUILL OF SERAPHIM (title screen). WASM ETag `W/"9c1a946ab356c9fbaba694a8351484a3"`, JS ETag `W/"7af53d27177f211bd3afc7aa98feca96"` (unchanged since the 15:43 check).
- **Seed:** VEIN51A7
- **Recording Start (ET):** 2026-12-28 16:13:22 EST. Context closed 16:21:39 EST.
- **Active Gameplay Duration:** 481.56 s (~8.0 min), video ~10 s to ~492 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 496.6 s, 12,416 frames, 17.2 MB.
- **Harness:** Headless Chromium, 960×540 viewport and canvas, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Box idle before start (load 0.06).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses. One warning: `No available adapters.`

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 375,497 rAF frames)
- `avgFps`: **779.75** · `avgFrameMs`: **1.28 ms** (15:43 run: 770.43 FPS / 1.30 ms)
- `p50`: **1.1 ms** · `p95`: **2.8 ms** · `p99`: **4.2 ms** · `max`: **14.4 ms** · `p1LowFps`: 238.1
- **90 FPS budget (≤11.11 ms):** **99.9963%** (14 frames over)
- **120 FPS budget (≤8.33 ms):** **99.98%**
- ≤16.67 ms (60 FPS): 100%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. 30-second windows: 742.9–809.3 FPS after the startup window.

## Gameplay Coverage
- **Title:** V11.10.0, `BEGIN DESCENT` / `CONTROLS AND ABILITIES`. Started with a click on `BEGIN DESCENT`; gameplay confirmed at ~00:10 (NAVE GATE, HP 6/6).
- **Rooms (3 unique, 14 transitions):** NAVE GATE, DROWNED CLOISTER, SUNKEN SANCTUM.
- **Stances:** VESPER BLADE, CHOIR HALBERD, PRISM TWIN-FANGS (21 changes).
- **Boss:** VESPER-PUPPET OF THE CHOIR engaged in 4 windows (01:10–01:56, 03:40–04:28, 05:14–06:02, 08:08–end); boss HP 46 → 44. Not defeated.
- **Combat:** `SERAPH STRIKE` callouts, pogo attempts (jump + Down+J), 21 player HP drops recorded, 4 deaths (deaths counter 0 → 4, never decreased). The first 3 respawned; the 4th happened as the loop ended, so that respawn was not tested.
- **Menus:** Tab map at ~00:36 (COMPLETION 1%), Escape closed it; Escape pause at ~00:40, Tab while paused stayed paused, Escape resumed. Late map (M) at ~07:26 showed COMPLETION 4% and closed cleanly.
- **Boundaries:** Harness "stuck" logs only at the ends of the explored area; the script reversed. No soft-lock or crash.

## Issues
None counted.

### NDR-1 — `SERAPH STRIKE` callout runs into the `SPIKE VEIN` hazard label
1. **Summary & Severity:** Needs Design Review (cosmetic; unclear whether floating labels are meant to stack).
2. **Build / Commit / Seed:** V11.10.0 / WASM `9c1a946a…` / VEIN51A7
3. **Steps to reproduce:**
   1. Open https://seraph-vein.apps.grok.bot at 960×540 and click `BEGIN DESCENT`.
   2. Go right into DROWNED CLOISTER.
   3. Stand just right of the spike hazard at the left end of the floor and attack with J.
4. **Expected vs. Actual:** Expected the two floating labels to stay apart. Actual: the `SERAPH STRIKE` callout is drawn right up against `SPIKE VEIN` so they read as one line (`SPIKE VEINSERAPH STRIKE`).
5. **Evidence:** `playtest.mp4` 00:59.5 (`verify/s_59.5.png`); labels are adjacent but separate at 06:11 (`verify/s_371.png`).

Note: `SPIKE VEIN` is a world-space label above the hazard, not a fixed HUD element.
