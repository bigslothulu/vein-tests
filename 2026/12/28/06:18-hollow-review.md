# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 06:18 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.6 THE ROSE-GLASS CRUCIBLE` (title screen). WASM ETag `c2fa793f…`, JS ETag `4b2307c2…`. Unchanged since the 04:22 run.
- **Seed:** none shown on the title, F3 overlay, or map
- **Recording Start (ET):** 2026-12-28 06:18 EST
- **Active Gameplay Duration:** 480.5 s (~8.0 min). The MP4 is 491.2 s, 960×540, 12,279 frames.
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 68,998 rAF frames)
- `avgFps`: **143.60** (`avgFrameMs`: **6.96 ms**)
- `p50`: **6.8 ms** · `p95`: **9.6 ms** · `p99`: **11.6 ms** · `max`: **28.0 ms** · `p1LowFps`: 86.21 · `minFps`: 35.71
- **90 FPS budget (`≤11.11 ms`):** **98.65%** of frames
- **120 FPS budget (`≤8.33 ms`):** **84.66%** of frames
- `≤16.67 ms` (60 FPS): 99.94%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. Sub-ms deltas: 75.
- The 90 FPS budget is met. The 120 FPS budget is still not consistently held, though it improved from 77.55% at 04:22 to 84.66% on the same build.

## Gameplay Coverage
- The title was clean. Enter started the game at `00:06`, and gameplay was confirmed at `00:09` (`MOSS SHRINE`, HP 5/5).
- **Rooms (8 unique, 23 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`, and `CHAIN FOUNDRY`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`.
- **NPCs:** `ARCHIVIST SCRIBE`, `BLIND BELL-FOUNDER`, `HOLLOW PILGRIM`. There was no boss this run.
- **Deaths:** 2 (`THE VEIL CLOSES` at `03:28`, plus another death at `06:15` in `CHAIN FOUNDRY`). `R` respawn worked. Tab while dead (`03:30`) correctly did nothing.
- **Menus:**
  - The F3 overlay (`00:29–00:31`), Pause (`07:27`), and Map `CARTOGRAPHER'S PARCHMENT` (`07:31`) opened and closed cleanly and were legible.
  - Enter at `00:29` did not open the shrine loadout, because the player wasn't at the shrine. The loadout itself was not tested.
- There was no flicker, no black frames, no shader breakage, and no soft-locks. Motion was smooth.

## Visual verification
- Checked full frames, including `02:00`, `02:20`, `02:50`, `04:33`, and `07:30`. The top-center banners sat above the `LANTERN WELL` bell ring and remained fully legible, with only background ropes or pillars behind some of them.

## Issues
None found this run.
