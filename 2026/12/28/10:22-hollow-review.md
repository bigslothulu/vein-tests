# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 10:22 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (+1 Needs Design Review)
**Performance:** 90 FPS and 120 FPS targets not met this run (77.91 FPS avg). This was a drop vs. the 08:21 run on the same build. See the performance note below.

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** WASM ETag `c2fa793f…`, JS ETag `4b2307c2…` (unchanged since 04:22, `3.6.6 THE ROSE-GLASS CRUCIBLE`)
- **Seed:** none exposed
- **Recording Start (ET):** 2026-12-28 10:22 EST
- **Active Gameplay Duration:** 482.7 s (~8.0 min; MP4 495.2 s, 960×540, 12,380 frames, 12.3 MB)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 37,607 rAF frames)
- `avgFps`: **77.91** (`avgFrameMs`: **12.84 ms**)
- `p50`: **11.8 ms** · `p95`: **21.5 ms** · `p99`: **34.5 ms** · `max`: **357.1 ms** · `p1LowFps`: 28.99
- **90 FPS budget (`≤11.11 ms`):** **39.14%** of frames (08:21: 91.86%)
- **120 FPS budget (`≤8.33 ms`):** **5.47%** of frames (08:21: 47.75%)
- `≤16.67 ms` (60 FPS): 91.06%
- **Stalls:** **19 >100 ms**, **1 >250 ms** (357 ms).
- **Performance note (Needs Investigation):** The build hashes are identical to the 08:21 run (114.89 FPS, 0 stalls >100 ms). The 30-second windows were steady at 61–86 FPS. The box load average was about 10 on 8 cores at the start of this run. I can't attribute this drop to the game. It is likely contention on the test host. Re-measure before treating it as a regression.

## Gameplay Coverage
- The title was clean. Enter started the game, and gameplay was confirmed at about `00:10` (`MOSS SHRINE`, HP 5/5).
- **Rooms (8 unique, 40 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `MOLTEN SPAN`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOSS RELIQUARY`, `CHAIN FOUNDRY`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`. The F3 overlay worked (`00:29–00:30`). No boss this run.
- **Deaths:** 8 (debug `deaths: 8`). `R` respawned the player every time.
- **Menus:** Pause (`07:25`) and Map (`07:28`) opened and closed cleanly. Tab while dead left the death modal in place (`01:01`). SHRINE LOADOUT did not open from the Enter test at about `00:30` (same as earlier runs).
- The `PRIS…` label at the right edge in `MOSS RELIQUARY` (`02:59`) is a world-space label partly beyond the camera edge, not a clipping bug. Room changes at `02:59–03:04` are normal door transitions.

## Issues

### NDR-1 — Death in CHAIN FOUNDRY cut straight to the MOSS SHRINE respawn with no visible death screen
1. **Summary & Severity:** Needs Design Review (Minor if unintended). Other deaths showed the death screen. This one did not.
2. **Build / Commit / Seed:** WASM `c2fa793f…` / JS `4b2307c2…` / no seed
3. **Steps to reproduce:**
   1. Start a new game and reach `CHAIN FOUNDRY`.
   2. Get down to 1 HP. In this run, the player was moving left with jump, dash, and attack inputs.
   3. Take the lethal hit.
4. **Expected vs. Actual:** I expected the death screen to show before respawn, as it did for the other 7 deaths. Instead, the frame at `04:33.8` shows `CHAIN FOUNDRY` at 1 HP. The next sampled frame (`04:34.0`, 0.2 s later) shows `MOSS SHRINE` at 5/5 HP, and no death screen appears in the frames after. Debug state reported `dead/modal:death` shortly after, and `R` was pressed then. This may be an instant-respawn hazard by design.
5. **Evidence:** `playtest.mp4` `04:33–04:37`. Frame strip at `verify/h_seq.png` (5 fps). `telemetry.json` timeline `death-detected-in-explore` at videoSec 275.3.
