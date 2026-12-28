# Seraph Vein v11.5.0 — Uncapped-FPS Playtest Review (2026-12-28 12:41 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (+2 Needs Design Review)
**Performance:** 90 FPS and 120 FPS targets met (873.30 FPS avg, 99.99% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** Title screen reads `V11.5.0 THE QUILL OF SERAPHIM`. WASM ETag `W/"5073a98c0e8f7de39decf8e9d894c2f2"`, JS ETag `W/"afffbbca3e43f1fd7d5a1bc63c8feb81"`, document ETag `W/"7c0d6b4532803a32d097b5b46af7dadd"` (document last-modified Mon, 28 Dec 2026 17:39:46 GMT = 12:39 PM EST). Both asset ETags differ from the 12:17 v11.4.0 run (WASM `f749493e…`, JS `70935fec…`). Commit `a3805d9` is not exposed by the live build.
- **Seed:** `VEIN51A7` (debug state)
- **Recording Start (ET):** 2026-12-28 12:41:09 EST
- **Active Gameplay Duration:** 483.0 s (~8.05 min; MP4 493.6 s, 960×540, 12,341 frames, 11,983,357 bytes)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. Host load average before start: 0.10, 2.67, 4.48.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`; 1 info: `GPU ready backend=Gl`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 421,842 rAF frames)
- `avgFps`: **873.30** (`avgFrameMs`: **1.15 ms**)
- `p50`: **1.0 ms** · `p95`: **2.6 ms** · `p99`: **4.0 ms** · `max`: **15.7 ms** · `p1LowFps`: **250**
- **90 FPS budget (`≤11.11 ms`):** **100%** of frames (12 frames above)
- **120 FPS budget (`≤8.33 ms`):** **99.99%** of frames (55 frames above)
- `≤16.67 ms` (60 FPS): **100%**
- **Stalls:** **0 >100 ms**, **0 >250 ms**. 30-second windows ranged from 821 to 959 FPS.
- Note: 201,092 deltas were under 1 ms (3,803 exactly 0). The deltas still sum to the 483.0 s window, and the game's own debug `fps` read 833–1250, so the high rate is consistent rather than a double-count artifact. Compared with v11.4.0 at 12:17 (217.26 FPS, 4.60 ms).

## Gameplay Coverage
- Title menu clean. `BEGIN DESCENT` clicked at ~00:06; gameplay confirmed at ~00:09 (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, 18 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`. The route stayed in these three rooms; later rooms and shrines were not reached. No shrine loadout opened, and all abilities stayed locked.
- **Stances:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS` (Q cycled all three).
- **Combat:** `SERAPH STRIKE` triggered repeatedly. Boss pre-attack windup rings (white and orange circles) were visible around `VESPER-PUPPET OF THE CHOIR`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` engaged in `SUNKEN SANCTUM` (title card ~01:04). Debug boss HP stayed at 46 on every poll, so the boss was not damaged during this scripted pass.
- **Deaths:** 5 respawns (HP restored to 6/6 in `NAVE GATE` at ~01:15, ~02:27, ~04:45, ~06:13, ~07:45). Debug `deaths` = 5. `R` recovered every time. The FALLEN screen reads `PRESS JUMP TO RISE`.
- **Menus:** Tab map (~00:36), Escape while map open returned to play, Escape pause (~00:40), Tab while paused stayed on pause, late M map (~07:27) and Escape pause (~07:31) opened and closed cleanly.

## NDR-1 Check — flat translucent dark-red rectangle during SERAPH STRIKE
**Still present on v11.5.0.** Confirmed on full extracted frames at `00:44.8`, `00:45.8`, `00:55.0`, `06:45.6`, and `07:51.0`, each while the `SERAPH STRIKE` label is shown. The rectangle measures about **134×68 px** (v11.4.0 evidence frames measured about 136 px wide), flat, semi-transparent dark red (center color about rgb(75, 20, 32)), beside or ahead of the player. It also appears near the top of the screen in the boss room (`01:07.8`) and on a FALLEN screen (`07:42.2`).

## Issues

### NDR-1 — Flat, translucent dark-red rectangles appear near the player during SERAPH STRIKE
1. **Summary & Severity:** Needs Design Review (Minor if unintended). Still reproduces on v11.5.0.
2. **Build / Commit / Seed:** `V11.5.0` / WASM `5073a98c…` / JS `afffbbca…` / seed `VEIN51A7` (reported commit `a3805d9`, not exposed live)
3. **Steps to reproduce:**
   1. Start a game (`BEGIN DESCENT`).
   2. Attack near enemies in `NAVE GATE` or `DROWNED CLOISTER` until `SERAPH STRIKE` triggers.
   3. Watch the area beside or ahead of the player.
4. **Expected vs. Actual:** Expected a styled strike effect, or that the v11.4.0 rectangle would be gone. Instead a flat, untextured, semi-transparent dark-red rectangle (~134×68 px) still appears beside the player during `SERAPH STRIKE`.
5. **Evidence:** `playtest.mp4` at `00:44.8`, `00:45.8`, `00:55.0`, `06:45.6`, `07:51.0`. Full frames: `verify/s_44.8.png`, `verify/s_45.8.png`, `verify/s_55.0.png`, `verify/s_405.6.png`, `verify/s_471.0.png`.

### NDR-2 — Gameplay backgrounds are nearly empty compared with v11.4.0
1. **Summary & Severity:** Needs Design Review. The lean v11.5.0 build may have simplified the cathedral art on purpose.
2. **Build / Commit / Seed:** `V11.5.0` / WASM `5073a98c…` / JS `afffbbca…` / seed `VEIN51A7`
3. **Steps to reproduce:**
   1. Start a game and enter `NAVE GATE`.
   2. Compare the room background with the v11.4.0 12:17 run.
4. **Expected vs. Actual:** v11.4.0 `NAVE GATE` showed arches, pillars, light shafts, and background props. v11.5.0 shows a flat dark navy backdrop with platforms, the pool, and a few small props, in all three rooms visited, for the whole run. The title screen is unchanged in style. Not classified as a bug because the simplification may be intended.
5. **Evidence:** `verify/s_44.8.png`, `seraph-vein/start.png`, `seraph-vein/midX.png`; v11.4.0 comparison `/workspace/vein-qa/2026-12-28-1210/seraph-vein/start.png`.
