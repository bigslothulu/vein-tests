# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 10:13 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Performance:** 120 FPS target met on average (121.09 FPS), but frame-time budgets dropped sharply vs. the 08:12 run on the same build. See the performance note below.

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** WASM ETag `f749493e…`, JS ETag `70935fec…` (unchanged from 07:37 / 08:12, `V11.4.0 THE QUILL OF SERAPHIM`)
- **Seed:** `72ZLBN58` (debug state)
- **Recording Start (ET):** 2026-12-28 10:13 EST
- **Active Gameplay Duration:** 480.6 s (~8.0 min; MP4 492.5 s, 960×540, 12,313 frames, 10.9 MB)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 58,203 rAF frames)
- `avgFps`: **121.09** (`avgFrameMs`: **8.26 ms**)
- `p50`: **7.1 ms** · `p95`: **17.0 ms** · `p99`: **33.4 ms** · `max`: **1065 ms** · `p1LowFps`: 29.94
- **90 FPS budget (`≤11.11 ms`):** **83.25%** of frames (08:12: 98.37%)
- **120 FPS budget (`≤8.33 ms`):** **65.15%** of frames (08:12: 91.40%)
- `≤16.67 ms` (60 FPS): 94.75%
- **Stalls:** **24 >100 ms**, **3 >250 ms**. The >250 ms stalls were at startup (`00:23`, 259 ms), `01:35` (322 ms), and the end-of-run screenshot (`08:12`, 1065 ms, harness artifact). Clusters of 100–190 ms stalls appeared at `00:23–00:27`, `01:33–01:35`, `03:04–03:23`, `03:56–03:58`, and `05:36–05:42`.
- **Performance note (Needs Investigation):** The build hashes are identical to the 08:12 run (193.22 FPS, 0 stalls >100 ms). The 30-second windows were lower all the way through (78–161 FPS vs. 170–210). The box load average was about 10 on 8 cores when this run finished. I can't attribute this drop to the game. It is likely contention on the test host. Re-measure before treating it as a regression.

## Gameplay Coverage
- The title menu was clean. `BEGIN DESCENT` was clicked at about `00:06`, and gameplay was confirmed at `00:07` (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, 30 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged in `SUNKEN SANCTUM`. Its title card appeared at `03:46`, and its HP bar stayed visible. The boss was not damaged (HP 46/46 at the end).
- **Deaths:** Telemetry detected 7 deaths, and `R` respawned the player every time. FALLEN screens appeared at `01:16`, `01:55`, `02:32`, `03:49`, `06:00`, and `06:35`. The run ended on a FALLEN screen at `08:10`.
- **Menus:** Map (`00:36`, `07:28`), Escape-while-map, Pause (`00:42`, `07:32`), and Tab-while-paused all opened and closed cleanly.
- **`SANCTUM ASTROLABE GRAVITY FOLDS`:** The event fired at about `03:55`. The player then went to the dark upper area with green dashed platforms (`03:56–04:03`), the same behavior as the 08:12 run. The video model reported a tilted world, untextured platforms, and a rotated HUD. I checked frames each second from `03:56` to `04:03` and found no tilt or rotated HUD. The HUD was upright and legible. Not counted.
- **`CONCLAVE TURF WAR`** appeared in `NAVE GATE` (`03:55`, `04:03`). This is intended behavior per the developer. Not counted.
- The video model also reported the player off-screen at `04:20–04:24`. The frame at `04:22` shows the player on screen near the left pillar, so this is not counted.

## Issues
No confirmed bugs. One open item: the performance drop above (Needs Investigation, likely environmental).
