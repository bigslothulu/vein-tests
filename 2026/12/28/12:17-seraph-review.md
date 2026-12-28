# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 12:17 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (+1 Needs Design Review)
**Performance:** 90 FPS and 120 FPS targets met (217.26 FPS avg, 95.75% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** WASM ETag `f749493e…`, JS ETag `70935fec…` (unchanged, `V11.4.0 THE QUILL OF SERAPHIM`)
- **Seed:** `72ZLBN58` (debug state)
- **Recording Start (ET):** 2026-12-28 12:17 EST
- **Active Gameplay Duration:** 480.5 s (~8.0 min; MP4 491.2 s, 960×540, 12,280 frames, 15.8 MB)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. The box was idle when the run started (load average 0.14).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 104,397 rAF frames)
- `avgFps`: **217.26** (`avgFrameMs`: **4.60 ms**). This is the best result on this build (08:12: 193.22).
- `p50`: **4.5 ms** · `p95`: **8.1 ms** · `p99`: **10.4 ms** · `max`: **68.7 ms** · `p1LowFps`: 96.15
- **90 FPS budget (`≤11.11 ms`):** **99.40%** of frames
- **120 FPS budget (`≤8.33 ms`):** **95.75%** of frames
- `≤16.67 ms` (60 FPS): 99.96%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. The 30-second windows ranged from 186 to 236 FPS.
- The lower numbers in the 10:13 run (121 FPS) were not reproduced on the same build. That drop was caused by load on the test host, not by the game.

## Gameplay Coverage
- The title menu was clean. `BEGIN DESCENT` was clicked at about `00:07`, and gameplay was confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Rooms (5 unique, 30 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL`, `SALT CRYPT`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged in `SUNKEN SANCTUM`. Its title card faded out normally around `03:27`.
- **Deaths:** 9 FALLEN screens (`01:22`, `02:03`, `02:37`, `03:45`, `04:30`, `05:05`, `06:00`, `06:18`, `07:34`). `R` respawned the player every time.
- **Menus:** Map (`00:35`, `07:26`), Escape-while-map, Pause (`00:39`, `07:30`), and Tab-while-paused all opened and closed cleanly.
- **`CONCLAVE TURF WAR`** appeared in `DROWNED CLOISTER` (`07:33`). This is intended behavior per the developer.

## Issues

### NDR-1 — Flat, translucent dark-red rectangles appear near the player during SERAPH STRIKE
1. **Summary & Severity:** Needs Design Review (Minor if unintended). It could be a placeholder or debug hitbox draw rather than a finished effect.
2. **Build / Commit / Seed:** WASM `f749493e…` / JS `70935fec…` / `72ZLBN58`
3. **Steps to reproduce:**
   1. Start a game and go to `DROWNED CLOISTER` or `SALT CRYPT`.
   2. Attack near enemies until `SERAPH STRIKE` triggers.
   3. Watch the area beside or ahead of the player.
4. **Expected vs. Actual:** I expected the strike effect to match the game's art style. Instead, an untextured, semi-transparent dark-red rectangle (about 70×40 px) flashes for about 0.2–0.4 s beside the player, then disappears.
5. **Evidence:** `playtest.mp4` at `05:49`, `05:50`, `06:14`, and `07:33`. Frames are in `verify/s_ab.png` (05:49.3 and 07:33.5) and `verify/s_flash.png`.
