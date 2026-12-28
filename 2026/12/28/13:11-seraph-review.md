# Seraph Vein v11.6.0 — Uncapped-FPS Playtest Review (2026-12-28 13:11 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (+3 Needs Design Review: NDR-2 partial, Prism Twin-Fangs slash color, boss nameplate overlap)
**Performance:** 90 FPS and 120 FPS targets met (727.27 FPS avg, 99.98% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** Title screen reads `V11.6.0 THE QUILL OF SERAPHIM`. WASM ETag `W/"1f9916d028958eff0901ab7d08a17b5a"`, JS ETag `W/"f78dd3b2fe50655fccba085455338947"`, document ETag `W/"c7b0e58ff8bcde6711b66f009d5540f8"` (document last-modified Mon, 28 Dec 2026 18:09:02 GMT = 1:09 PM EST). Both asset ETags differ from v11.5.0 (WASM `5073a98c…`, JS `afffbbca…`). Reported commit `aec624863c978f6d17136eb14e96a71ffabd5f8a` is not exposed by the live build.
- **Seed:** `VEIN51A7` (debug state)
- **Recording Start (ET):** 2026-12-28 13:11:25 EST (`13:11`)
- **Active Gameplay Duration:** 481.42 s (~8.02 min; MP4 491.84 s, 960×540, 12,296 frames, 13,213,667 bytes)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. Host load average before start: 0.34, 0.38, 1.89. Output directory `/workspace/vein-qa/2026-12-28-1310/seraph-vein/`.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`; 1 info: `GPU ready backend=Gl present=AutoNoVsync`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 350,124 rAF frames)
- `avgFps`: **727.27** (`avgFrameMs`: **1.38 ms**)
- `p50`: **1.2 ms** · `p95`: **3.1 ms** · `p99`: **4.5 ms** · `max`: **17.8 ms** · `p1LowFps`: **222.22**
- **90 FPS budget (`≤11.11 ms`):** **99.996%** of frames (14 frames above)
- **120 FPS budget (`≤8.33 ms`):** **99.979%** of frames (72 frames above)
- **60 FPS budget (`≤16.67 ms`):** **99.999%** of frames (2 frames above)
- **Stalls:** **0 >100 ms**, **0 >250 ms**
- Compared with v11.5.0 at 12:41 (873.30 FPS, 1.15 ms). Still far above both targets. 76,542 deltas were under 1 ms (2,120 exactly 0); deltas sum to the 481.42 s window.

## Gameplay Coverage
- Title menu clean. Gameplay confirmed at ~00:09 (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, 20 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`. Later rooms and shrines were not reached. All abilities stayed locked.
- **Stances:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS` (Q cycled all three repeatedly).
- **Combat:** `SERAPH STRIKE` triggered in all three stances.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` engaged in `SUNKEN SANCTUM` with visible pre-attack windup rings. Debug boss HP stayed at 46 on every poll, so the boss was not damaged during this scripted pass.
- **Deaths:** 5 (debug `deaths` = 5). HP restored to 6/6 in `NAVE GATE` at ~01:57, ~02:47, ~04:31, ~06:31, and ~07:39. The harness recovered every detected death with `R` (detected at 02:46.6, 06:30.7, and 07:38.6). Two further HP restorations (01:56.9 and 04:30.9) happened between scripted death checks; the end-state death counter is 5. FALLEN screen reads `PRESS JUMP TO RISE` (confirmed at 04:29.2 and 07:37.0).
- **Menus:** Tab map (~00:35, VEIN MAP, completion 1%), Escape while map open returned to play, Escape pause (~00:39), Tab while paused stayed on pause, late M map (~07:25, completion 4%) and Escape pause (~07:29) opened and closed cleanly.

## NDR-1 Check — flat translucent dark-red rectangle during SERAPH STRIKE
**Dark-red hit plate is gone on v11.6.0.** Full frames inspected during `SERAPH STRIKE` show no flat translucent dark-red rectangle.
- **VESPER BLADE:** silver-white crescent slash confirmed at `00:46.6` (`verify/full_46.6.png`).
- **CHOIR HALBERD:** golden-orange / crimson crescent cleave confirmed at `01:03.2` (`verify/full_63.2.png`).
- **PRISM TWIN-FANGS:** stylized arcs are present, but they read as gray circular rings around the player (`02:29.6`, `verify/prism_149.6_full.png`) and a pale crescent (`02:29.9`), not dual cyan-violet cross-slashes. Ring pixels median about rgb(103, 121, 123). See NDR-3.

## NDR-2 Check — atmospheric backgrounds
**Partial.** Faint dark vertical pillars are restored behind the platforms in `NAVE GATE`, `DROWNED CLOISTER`, and `SUNKEN SANCTUM`. They are visible on normal frames and clearer when brightness is stretched. v11.5.0 `NAVE GATE` start has no such pillars. Faint diagonal light shafts, arches, and the richer v11.4.0 background props are not restored. Upper-background brightness of v11.6.0 start matches v11.5.0 (mean 24.8 vs 24.78) and is well below v11.4.0 (mean 42.94). Foreground platforms, player, enemies, and HUD remain readable. See NDR-2.

## Issues

### NDR-2 — Pillars restored, but light shafts / arches from v11.4.0 are not
1. **Summary & Severity:** Needs Design Review. Pillars are back; the claimed faint light shafts are not visible.
2. **Build / Commit / Seed:** `V11.6.0` / WASM `1f9916d0…` / JS `f78dd3b2…` / seed `VEIN51A7` (reported commit `aec6248`, not exposed live)
3. **Steps to reproduce:**
   1. Start a game (`BEGIN DESCENT`) and enter `NAVE GATE`.
   2. Compare the background with v11.5.0 and v11.4.0.
   3. Repeat in `DROWNED CLOISTER` and `SUNKEN SANCTUM`.
4. **Expected vs. Actual:** Expected restored atmospheric dark nave/foundry pillars and faint light shafts. Actual: faint vertical pillars are present behind platforms in all three rooms; diagonal light shafts and arches seen in v11.4.0 are absent. Backgrounds remain much darker and simpler than v11.4.0. Foreground readability is fine.
5. **Evidence:** `verify/room_20.png`, `verify/room_58.png`, `verify/room_70.png`, `verify/bg_stack_stretched.png`, `verify/bg_versions_stretched.png`; comparisons `/workspace/vein-qa/2026-12-28-1240/seraph-vein/start.png` (v11.5.0) and `/workspace/vein-qa/2026-12-28-1210/seraph-vein/start.png` (v11.4.0).

### NDR-3 — Prism Twin-Fangs SERAPH STRIKE shows gray rings, not dual cyan-violet cross-slashes
1. **Summary & Severity:** Needs Design Review. The dark-red plate is gone and a stance-specific arc exists, but the Prism effect does not match the described cyan-violet cross-slashes.
2. **Build / Commit / Seed:** `V11.6.0` / WASM `1f9916d0…` / JS `f78dd3b2…` / seed `VEIN51A7`
3. **Steps to reproduce:**
   1. Start a game and cycle stance with Q to `PRISM TWIN-FANGS`.
   2. Attack until `SERAPH STRIKE` triggers, in `DROWNED CLOISTER`.
   3. Watch the effect around the player.
4. **Expected vs. Actual:** Expected dual cyan-violet cross-slashes. Actual: gray circular rings around the player at `02:29.6`, then a pale crescent at `02:29.9`. No cyan-violet cross-slash was confirmed on full frames.
5. **Evidence:** `verify/prism_149.6_full.png`, `verify/prism_ring_zoom.png`, `verify/full_149.9.png`, `verify/prism_seq_zoom.png`.

### NDR-4 — Boss nameplate overlaps the player in `SUNKEN SANCTUM`
1. **Summary & Severity:** Needs Design Review. The bottom-center boss name is drawn under the player when the player stands on the nameplate.
2. **Build / Commit / Seed:** `V11.6.0` / WASM `1f9916d0…` / JS `f78dd3b2…` / seed `VEIN51A7`
3. **Steps to reproduce:**
   1. Start a game and reach `SUNKEN SANCTUM`.
   2. Engage `VESPER-PUPPET OF THE CHOIR`.
   3. Stand near the bottom center, over the boss nameplate.
4. **Expected vs. Actual:** Expected the boss name to stay readable. Actual: at `01:10`, the player sprite covers the middle of `VESPER-PUPPET OF THE CHOIR`. The pink HP bar under the name remains visible. Whether the nameplate is meant to sit behind the player is unclear.
5. **Evidence:** `verify/room_70.png`.
