# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 04:22 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** `3.6.6 THE ROSE-GLASS CRUCIBLE` (title screen) — WASM ETag `c2fa793f…`, JS ETag `4b2307c2…` (**new build**; last run was `3.6.4`, WASM `e5c8c569…`)
- **Seed:** none shown on title, F3 overlay, or map
- **Recording Start (ET):** 2026-12-28 04:22 EST
- **Active Gameplay Duration:** 481.7 s (~8.0 min; MP4 494.0 s, 960×540, 12,349 frames)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 64,845 rAF frames)
- `avgFps`: **134.60** (`avgFrameMs`: **7.43 ms**)
- `p50`: **7.2 ms** · `p95`: **10.3 ms** · `p99`: **12.9 ms** · `max`: **37.5 ms** · `p1LowFps`: 77.52
- **90 FPS budget (`≤11.11 ms`):** **97.42%** of frames
- **120 FPS budget (`≤8.33 ms`):** **77.55%** of frames
- `≤16.67 ms` (60 FPS): 99.78%
- **Stalls:** **0 >100 ms**, **0 >250 ms** (last run: 1,126 / 154). Sub-ms deltas: 64.
- The stall-and-burst pattern from earlier runs is gone. The 90 FPS budget is met, but 120 FPS is not consistently held (p50 is 7.2 ms, so frames sit close to the 8.33 ms line).

## Gameplay Coverage
- Title was clean. Enter started the game at `00:08`, and gameplay was confirmed shortly afterward (`MOSS SHRINE`, HP 5/5).
- **Rooms (8 unique, 31 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`, `CHAIN FOUNDRY`, `MOSS RELIQUARY`, `ROOT CROSSING`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`.
- **NPCs:** `ARCHIVIST SCRIBE` (`00:23`), `BLIND BELL-FOUNDER` (`00:25`), `HOLLOW PILGRIM` (`00:26`), `LORE OBELISK` (`01:38`). No boss this run.
- **Deaths:** 2 (`THE VEIL CLOSES` at `01:32` and `02:13`). `R` respawn worked. Tab while dead (`01:35`) correctly did nothing.
- **Menus:** Pause (`07:30`) and Map (`07:34`) opened, closed, and were legible. The F3 overlay (`00:30–00:34`) was fine. Enter at `00:30` did not open the shrine loadout because the player wasn't at the shrine. The `ENTER LOADOUT` prompt shows at `01:35` and `02:15`, but the loadout itself was not tested.
- No flicker, black frames, shader breakage, or soft-locks. Motion was smooth.

## Visual verification
- The `LOAD-BEARING STONE` (`00:36`) and `THE BELL OPENS A SIGHTLINE` (`03:25`) banners in `LANTERN WELL` sat above the bell ring. Lines from the ring or tether passed behind the banners, but both banners remained legible. The previously reported overlap with the bell ring did not reproduce.

## Issues
- No confirmed gameplay or UI bugs.
