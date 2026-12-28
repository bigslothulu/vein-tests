# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 14:20 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Performance:** 90 FPS and 120 FPS targets met with large headroom (642.37 FPS avg, 99.96% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** **NEW** `V11.7.0 THE QUILL OF SERAPHIM`. WASM ETag `29423e20…`, JS ETag `d4bfb5fb…` (was V11.4.0 `f749493e…` / `70935fec…`)
- **Seed:** none captured this run
- **Recording Start (ET):** 2026-12-28 14:20 EST
- **Active Gameplay Duration:** 482.9 s (~8.0 min; MP4 493.3 s, 960×540, 12,332 frames, 18.8 MB)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. The box was idle at the start (load average 0.65).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 310,195 rAF frames)
- `avgFps`: **642.37** (`avgFrameMs`: **1.56 ms**). That is about 3× the previous build (12:17: 217.26).
- `p50`: **1.4 ms** · `p95`: **3.4 ms** · `p99`: **5.0 ms** · `max`: **15.9 ms** · `p1LowFps`: 200
- **90 FPS budget (`≤11.11 ms`):** **99.99%** of frames
- **120 FPS budget (`≤8.33 ms`):** **99.96%** of frames
- `≤16.67 ms` (60 FPS): 100%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. The 30-second windows ranged from 593 to 653 FPS.

## Gameplay Coverage
- The title showed `V11.7.0`, and the menu was clean. `BEGIN DESCENT` was clicked at about `00:07`. Gameplay was confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, 21 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`.
- **Stances:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`. **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged.
- **Deaths:** 4. FALLEN screens appeared at `02:01`, `03:26`, `05:31`, and `07:10`. Jump/`R` respawned the player every time.
- **Menus:** Map (`00:33`, `07:27`), Escape-while-map, Pause (`00:38`, `07:30`), and Tab-while-paused all opened and closed cleanly.
- **Regression check:** The 12:17 NDR-1 (a translucent dark-red rectangle beside the player during `SERAPH STRIKE`) did not reproduce on this build. **Resolved.**
- The `SPIKE VEIN` hazard label and icon at `06:59` sit next to the `SERAPH STRIKE` text. Both are readable (frame `verify/chk.png`, bottom-left). This is not counted as an issue.

## Issues
None found this run.
