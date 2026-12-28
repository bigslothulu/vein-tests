# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 14:41 EST)

**Status:** FAIL
**Bugs Found:** 0 Critical / 0 Major / 1 Minor
**Needs Design Review:** 0
**Performance:** 90 FPS and 120 FPS targets met with large headroom (743.23 FPS avg, 99.98% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** https://seraph-vein.apps.grok.bot
- **Build:** V11.8.0 THE QUILL OF SERAPHIM (title screen). Commit `9f41d688f97a723f30f064be6234ae625c5597b6` as stated in the release announcement; telemetry itself does not record a commit.
- **Seed:** VEIN51A7
- **Assets:** The game loaded `/seraph_vein.js` and `/seraph_vein_bg.wasm` from the site root. Both were last modified 2026-12-28 14:40:59 EST.
  - JS ETag: `W/"df80f6c4ef1e7288ecbc0e6dc87cc51c"`; live ETag matches.
  - WASM ETag: `W/"37cecc135d00c7ef5af2416cd0c7a01c"`; live root ETag matches. `/pkg/seraph_vein_bg.wasm` returns 404; the game does not use that path.
- **Recording Start (ET):** 2026-12-28 14:41:29 EST. Browser context closed at 14:49:47 EST.
- **Active Gameplay Duration:** 484.46 s (8 min 4.5 s), video 8.8 s to 493.2 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 25 fps, 499.160 s, 12,479 frames, 17,173,822 bytes, no audio track.
- **Harness:** Headless Chromium, native 960×540 canvas and viewport, device scale 1, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Initial load average 0.41. Quality tier at end: Performance.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses. One console warning: `No available adapters.` One info message: `GPU ready backend=Gl present=AutoNoVsync format=Rgba8UnormSrgb`.

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 360,063 rAF frames)
- `avgFps`: **743.23** · `avgFrameMs`: **1.35 ms** (previous V11.7.0: 642.37 FPS, 1.56 ms)
- `p50`: **1.2 ms** · `p95`: **3.0 ms** · `p99`: **4.5 ms** · `max`: **14.4 ms**
- `p1LowFps`: **222.22** · median instantaneous FPS 833.33 · minimum instantaneous FPS 69.44
- **90 FPS budget (≤11.11 ms):** **99.9989%** (360,059 / 360,063; 4 frames over). Stored summary rounds this to 100%.
- **120 FPS budget (≤8.33 ms):** **99.98%** (359,990 / 360,063; 73 frames over)
- **60 FPS budget (≤16.67 ms):** **100%**
- **Stalls:** **0 >100 ms**, **0 >250 ms**
- **30-second windows (from browser init):** 692.30–772.81 FPS across all 17 windows; complete windows after the first ranged from 696.68 to 772.81 FPS. Final partial window at 480 s: 771.40 FPS.
- Whole-session telemetry, including startup: 739.85 FPS average, max frame 37 ms, no stalls >100 ms.

## Gameplay Coverage
- **Title:** `title.png` shows V11.8.0 and only two menu options, `BEGIN DESCENT` and `CONTROLS AND ABILITIES`. Retired side modes are absent.
- **Rooms (3 unique, 24 transitions):** NAVE GATE (0), DROWNED CLOISTER (1), SUNKEN SANCTUM (40), all in SUNKEN NAVE. The remaining 38 rooms of the 41-room campaign were not visited.
- **Stances:** All 3 used: VESPER BLADE, CHOIR HALBERD, PRISM TWIN-FANGS; 22 stance changes recorded.
- **Boss:** VESPER-PUPPET OF THE CHOIR appeared 6 times in SUNKEN SANCTUM (66.8–108.8 s, 162.8–164.8 s, 226.8–234.8 s, 258.8–300.8 s, 378.8–384.8 s, 406.8–418.8 s). Every boss poll showed HP 46. No boss defeat recorded.
- **Menus:** Tab opened the map at 33.8 s; Escape closed it and returned to unpaused play. Escape opened Pause; Tab while paused left the game paused; Escape resumed. Late checks with M (446.3 s) and Escape (450.1 s) also opened and closed correctly.
  - The video frame `verify/menu_map_35.8.png` shows normal gameplay without a map. The direct screenshot `seraph-vein/mid1.png`, captured by the harness at the same logged time, matches the earlier video frames at 34.2–35.0 s, which have the dark map layout. `mid1.png` is pixel-identical to the previous V11.7.0 map screenshot. The late direct screenshot `mid4.png` has the same map layout. Video timestamps are approximate, so the 35.8 s video frame is attributed to timing offset around the Escape press, not counted as a bug.
- **Boundary events:** 18 harness "stuck" logs occurred only at x=11 and x=2789, the ends of the explored area, and the script reversed direction. No soft-lock or crash recorded. Final state: play, NAVE GATE, HP 5/6.

## Verification of v11.8.0 Changes
### Deaths counter — verified in recorded samples
`deaths` started at 0 and increased by exactly 1 for each of 6 deaths, ending at 6. It never decreased, and every respawn retained the new value. Four deaths were polled while in the `dead` state; deaths 1 and 6 occurred entirely between polls and were first observed after respawn.

| Death | Last poll before death | Dead-state poll | First poll after respawn |
|---|---|---|---|
| 1 | 114.8 s, DROWNED CLOISTER, HP 1, deaths 0 | Not polled | 116.8 s, NAVE GATE, HP 6, **deaths 1** |
| 2 | 178.2 s, DROWNED CLOISTER, HP 1, deaths 1 | 178.8 s, DROWNED CLOISTER, HP 0, **deaths 2** | 182.8 s, NAVE GATE, HP 6, **deaths 2** (R pressed) |
| 3 | 230.8 s, SUNKEN SANCTUM, HP 1, deaths 2 | 232.8 s, SUNKEN SANCTUM, HP 0, **deaths 3** | 234.8 s, NAVE GATE, HP 6, **deaths 3** (R pressed) |
| 4 | 346.8 s, NAVE GATE, HP 1, deaths 3 | 348.8 s, NAVE GATE, HP 0, **deaths 4** | 350.2 s, NAVE GATE, HP 6, **deaths 4** |
| 5 | 381.6 s, SUNKEN SANCTUM, HP 1, deaths 4 | 382.8 s, SUNKEN SANCTUM, HP 0, **deaths 5** | 384.8 s, NAVE GATE, HP 6, **deaths 5** |
| 6 | 484.8 s, DROWNED CLOISTER, HP 1, deaths 5 | Not polled | 486.8 s, NAVE GATE, HP 6, **deaths 6** |

`bossRush.deaths` mirrored the same 0→6 progression even though boss rush was inactive. The final state retained `deaths: 6`.

### Combat feedback and environment
- **Environment:** `start.png` shows pointed arches, diagonal light shafts, a few small specks consistent with dust motes, and a turquoise pool with surface marks. A single still cannot confirm that motes drift or that the pool shimmers. The minimal art style matches the previous V11.7.0 start screenshot closely.
- **Combat:** `verify/combat_217.png` (contact sheet) shows attack arcs and `SERAPH STRIKE` labels in DROWNED CLOISTER, including a switch to PRISM TWIN-FANGS. `verify/prism_223.1.png` shows PRISM TWIN-FANGS and a readable `SERAPH STRIKE` label above the player. Floating damage numbers and white hit-flashes could not be clearly identified in these images.
- **Not verified:** PARRY! / BREAK! callouts, pogo bounce and sparks, pogo audio chime (video has no audio), boss HUD, and boss phase-2 pulse. Boss HP remained 46 in all polls. The script logged 24 pogo attempts (jump, then Down+J). These unverified features are not counted as bugs.

## Bugs
### BUG-1 (Minor): Pause menu shows a duplicate QUALITY entry
1. **Summary & Severity:** Minor. The pause menu lists `QUALITY` with no value, immediately followed by `QUALITY  PERFORMANCE`.
2. **Build / Commit / Seed:** V11.8.0 / `9f41d688f97a723f30f064be6234ae625c5597b6` / VEIN51A7.
3. **Steps to reproduce:**
   1. Open https://seraph-vein.apps.grok.bot at 960×540.
   2. Click `BEGIN DESCENT`.
   3. In NAVE GATE, press Escape to pause.
   4. Read the pause menu entries.
4. **Expected vs. Actual:** Expected one quality entry showing the current setting. Actual entries are RESUME, CONTROLS AND ABILITIES, SERAPHIC RELICS, STANCE VESPER BLADE, QUALITY, QUALITY PERFORMANCE, AUDIO 100%. Pausing and resuming still work.
5. **Evidence:** `/workspace/vein-qa/2026-12-28-1440/verify/menu_pause_39.9.png`; `/workspace/vein-qa/2026-12-28-1440/seraph-vein/mid3.png`; video at approximately 00:39.9.
