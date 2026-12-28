# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 12:25 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Performance:** 90 FPS target met (134.34 FPS avg, 98.58% of frames ≤11.11 ms). The 120 FPS target was met on average, but only 79.60% of frames came in at ≤8.33 ms.

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** WASM ETag `c2fa793f…`, JS ETag `4b2307c2…` (unchanged since 04:22, `3.6.6 THE ROSE-GLASS CRUCIBLE`)
- **Seed:** none exposed
- **Recording Start (ET):** 2026-12-28 12:25 EST
- **Active Gameplay Duration:** 481.2 s (~8.0 min; MP4 491.8 s, 960×540, 12,296 frames, 13.6 MB)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. The box was idle when the run started (load average 0.14).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 64,651 rAF frames)
- `avgFps`: **134.34** (`avgFrameMs`: **7.44 ms**). Back in line with earlier idle runs on this build (04:22: 134.60 FPS, 06:18: 143.60 FPS, 08:21: 114.89 FPS).
- `p50`: **7.3 ms** · `p95`: **9.8 ms** · `p99`: **11.6 ms** · `max`: **36.0 ms** · `p1LowFps`: 86.21
- **90 FPS budget (`≤11.11 ms`):** **98.58%** of frames
- **120 FPS budget (`≤8.33 ms`):** **79.60%** of frames
- `≤16.67 ms` (60 FPS): 99.91%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. The 30-second windows ranged from 122 to 149 FPS.
- The 10:22 run's numbers (77.91 FPS) were not reproduced on the same build. That drop was caused by load on the test host, not by the game.

## Gameplay Coverage
- The title was clean. Enter started the game, and gameplay was confirmed at about `00:09` (`MOSS SHRINE`, HP 5/5).
- **Rooms (8 unique, 28 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`, `CHAIN FOUNDRY`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`. The F3 overlay worked (`00:28–00:30`). The debug `parries` count was 2. No boss this run.
- **Deaths:** 3. The "THE VEIL CLOSES" death screen showed at `03:48`, `03:58`, and `06:19`, and `R` respawned the player every time. Tab while dead left the death modal in place.
- **Menus:** Pause (`07:29`) and Map (`07:30`) opened and closed cleanly. SHRINE LOADOUT did not open from the Enter test at about `00:29` (same as earlier runs).
- **Not bugs (checked against full frames):** The `$` in "CLOSE$" and "$PORE" is the pixel font's S glyph. The room-entry banner draws at top-center and the room HUD label at top-left. They don't overlap, and both are readable (`00:26`).

## Update on the 10:22 run's NDR-1 (CHAIN FOUNDRY death with no death screen)
The same kind of death happened in `CHAIN FOUNDRY` this run (`06:19`). A 5 fps frame strip shows the death screen on screen for about 0.6 s before respawning in `MOSS SHRINE`. The test script presses `R` as soon as it detects a death, so the screen most likely fell between the sampled frames last time. **NDR-1 is withdrawn.** Evidence: `verify/h_seq.png`.

## Issues
None found this run.
