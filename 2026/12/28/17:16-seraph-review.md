# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 17:16 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Needs Design Review:** 0
**Performance:** 90 FPS and 120 FPS targets met with large headroom (775.48 FPS avg, 99.9813% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** https://seraph-vein.apps.grok.bot
- **Build:** V11.11.0 THE QUILL OF SERAPHIM (title screen). Expected commit `f1d43ad821e7d2390e78cfdcee2aa4e023b7906f`. WASM ETag `W/"06d31df21abecdff8c9973fdc95889f2"`, JS ETag `W/"6109dc4385a329d34e726dee57896be3"` (both changed vs. V11.10.0 `9c1a946a…` / `7af53d27…`).
- **Seed:** VEIN51A7
- **Recording Start (ET):** 2026-12-28 17:16:06 EST. Context closed 17:24:23 EST.
- **Active Gameplay Duration:** 483.84 s (~8.1 min), video ~8.6 s to ~492 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 494.44 s, 12,361 frames, 12,828,299 bytes.
- **Harness:** Headless Chromium, 960×540 viewport and canvas, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Host load before start: 0.55, 0.21, 0.95.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses. One warning: `No available adapters.`

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 375,211 rAF frames)
- `avgFps`: **775.48** · `avgFrameMs`: **1.29 ms** (16:13 V11.10.0 run: 779.75 FPS / 1.28 ms)
- `p50`: **1.1 ms** · `p95`: **3.0 ms** · `p99`: **4.5 ms** · `max`: **14.2 ms** · `p1LowFps`: 222.22
- **90 FPS budget (≤11.11 ms):** **99.9973%** (10 frames over)
- **120 FPS budget (≤8.33 ms):** **99.9813%** (70 frames over)
- ≤16.67 ms (60 FPS): 100%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. 30-second windows during gameplay: 728.78–801.31 FPS (startup window 705.86 FPS includes load; trailing partial window 841.76 FPS).

## Gameplay Coverage
- **Title:** V11.11.0, `BEGIN DESCENT` / `CONTROLS AND ABILITIES`. Started with a click on `BEGIN DESCENT`; gameplay confirmed at ~00:09 (NAVE GATE, HP 6/6, VESPER BLADE).
- **Rooms (3 unique, 16 transitions):** NAVE GATE, DROWNED CLOISTER, SUNKEN SANCTUM.
- **Stances:** VESPER BLADE, CHOIR HALBERD, PRISM TWIN-FANGS (17 changes).
- **Boss:** engaged in SUNKEN SANCTUM in 3 windows (01:09–01:49, 04:15–05:19, 06:17–07:19). Boss HP 46 → 43 in the first window and 46 → 45 in the third. Not defeated.
- **Combat:** `SERAPH STRIKE` callouts with drop shadow, pogo attempts (jump + Down+J), 20 player HP drops recorded, 4 deaths.
- **Deaths counter:** 0 → 1 (01:57) → 2 (03:45) → 3 (05:29) → 4 (07:27). Never decreased. Each increment stayed counted after shrine respawn in NAVE GATE (HP restored to 6), including the 4th death, which respawned at 07:37 via R.
- **Menus:** Tab opened Vein Map at ~00:35 (COMPLETION 1%); Escape closed the map. Escape pause at ~00:39 showed 7 unique rows (`RESUME`, `CONTROLS AND ABILITIES`, `SERAPHIC RELICS`, `STANCE  VESPER BLADE`, `QUALITY  PERFORMANCE`, `AUDIO  100%`, `RETURN TO TITLE`) with no duplicate `QUALITY`. Tab while paused stayed paused; Escape resumed. Late map check at ~07:28 landed while the player was FALLEN, so M and Tab did not open the map; Escape then opened Pause over the FALLEN screen, and Escape + R returned to play. Not counted as a bug (map input while dead is not established as required).
- **Boundaries:** Harness "stuck" logs only at the ends of the explored area; the script reversed. No soft-lock or crash. `phaseDash`, `wallCling`, and `doubleJump` stayed locked, so dash afterimages and wall-slide were not exercised.

## Targeted Checks
- **NDR-1 (SERAPH STRIKE vs SPIKE VEIN): resolved on the captured frame.** At 00:59.6 in DROWNED CLOISTER, `SPIKE VEIN` is at the left edge and `SERAPH STRIKE` is drawn above the player's halo, well to the right and higher, with clear space between them (`verify/s_59.6.png`, `verify/zoom_s_59.6.png`). The player is one platform right of the hazard, not standing immediately beside it. Frames where the player stood just right of the spike (02:31.4, 06:03.6) had no callout on screen, so the exact adjacent-attack moment was not captured. No overlap was seen.
- **Hooded seraph silhouette: partially observed.** Zoomed crops show the white halo ring, a dark head under the ring, a pale lower face, pale shoulder/wing masses, dark cloak, and pale legs (`verify/zoom_midX_player.png`, `verify/zoom_s_151.4_player.png`, `verify/zoom_start_vesper.png`). A distinct hood outline, directional glowing eyes, and shoulder trim were not clearly distinguishable at native 960×540. Jump knee-tuck and landing dust arcs were not observed in the inspected frames.
- **Stance weapons: observed as distinct.** VESPER BLADE holds a single pale blade (`start.png`). CHOIR HALBERD holds a long yellow shaft with a red head (`verify/s_151.4.png`). PRISM TWIN-FANGS shows two crossed blades, one cyan and one pink, carried across the body (`verify/s_172.9.png`, `verify/zoom_s_172.9_twinfangs.png`, NAVE GATE). Reverse-grip orientation is plausible from the blade angle but not unambiguous at this resolution.

## Issues
None counted. NDR-1 from V11.10.0 did not reproduce. No regression on the 7-row Pause menu, deaths counter, boss room, or combat.
