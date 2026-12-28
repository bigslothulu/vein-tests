# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 08:21 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Performance:** 90 FPS target met on average; 120 FPS target not met on average.

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.6 THE ROSE-GLASS CRUCIBLE` (title screen) — WASM ETag `c2fa793f…`, JS ETag `4b2307c2…` (unchanged since 04:22)
- **Seed:** none shown on title, F3 overlay, or map
- **Recording Start (ET):** 2026-12-28 08:21 EST
- **Active Gameplay Duration:** 482.8 s (~8.0 min; MP4 494.4 s, 960×540, 12,361 frames)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 55,462 rAF frames)
- `avgFps`: **114.89** (`avgFrameMs`: **8.70 ms**)
- `p50`: **8.4 ms** · `p95`: **11.8 ms** · `p99`: **14.2 ms** · `max`: **37.5 ms** · `p1LowFps`: 70.42 · `minFps`: 26.67
- **90 FPS budget (`≤11.11 ms`):** **91.86%** of frames
- **120 FPS budget (`≤8.33 ms`):** **47.75%** of frames
- `≤16.67 ms` (60 FPS): 99.72%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. Sub-ms deltas: 46.
- The in-game F3 overlay at `00:29–00:30` read about 103.5 FPS / 9.67 ms and 98.6 FPS / 10.15 ms.

## Gameplay Coverage
- The title was clean. Enter started the game at `00:06`, and gameplay was confirmed at `00:09` (`MOSS SHRINE`, HP 5/5).
- **Rooms (7 unique, 28 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`. **NPC lore:** `BLIND BELL-FOUNDER` (`00:24`). No boss this run.
- **Deaths:** 4. Rolling orb in `CISTERN` (`03:50`), rolling enemy in `ROOT CROSSING` (`04:00`), orb in `CISTERN` (`05:32`), and the molten floor in `MOLTEN SPAN` (`07:16`). `R` respawn worked every time. Tab while dead (`03:52`) correctly did nothing.
- **Menus:** The F3 overlay, Pause (`07:24–07:26`), and Map `CARTOGRAPHER'S PARCHMENT` (`07:28–07:30`) all opened and closed cleanly and were legible. The shrine loadout was not opened: Enter at `00:29` was not at the shrine.
- No flicker, black frames, shader breakage, or soft-locks.

## Visual verification
- At `02:25` and `03:20`, the `THE BELL OPENS A SIGHTLINE` banner in `LANTERN WELL` sat above the bell ring and was fully legible. A tether passed behind the banner at `02:25`. No banner overlap.

## Performance notes
- On the same build, average frame rate fell from 143.60 FPS (6.96 ms) at 06:18 to 114.89 FPS (8.70 ms). The share of frames within the 120 FPS budget fell from 84.66% to 47.75%. The cause of this drop was not determined.

## Issues
No confirmed gameplay or UI bugs.
