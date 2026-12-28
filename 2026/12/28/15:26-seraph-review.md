# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 15:26 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Needs Design Review:** 0
**Performance:** 90 FPS and 120 FPS targets met with large headroom (756.68 FPS avg, 99.97% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** https://seraph-vein.apps.grok.bot
- **Build:** V11.9.0 THE QUILL OF SERAPHIM (title screen, `title.png`). Commit `9896ef50b5ca8fd93cf730bde2510d7f564d1c56` as stated in the release announcement; telemetry does not record a commit.
- **Seed:** VEIN51A7
- **Assets:** Root `/seraph_vein_bg.wasm` ETag `W/"49a5aca483070ba3cbd136dfa6ee5202"` and root `/seraph_vein.js` ETag `W/"effe83da57927a1c54763c850d592f67"`. Both differ from v11.8.0 (`37cecc13…` / `df80f6c4…`). Loaded responses during the run matched these live ETags. Asset last-modified 2026-12-28 15:25:54–15:25:55 EST.
- **Recording Start (ET):** 2026-12-28 15:26:07 EST. Browser context closed at 15:34:22 EST.
- **Active Gameplay Duration:** 480.66 s (8 min 0.7 s), video 8.6 s to 489.3 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 25 fps, 491.440 s, 12,286 frames, 13,864,042 bytes, no audio track.
- **Harness:** Headless Chromium, native 960×540 canvas and viewport, device scale 1, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Load average before start: 0.24, 0.28, 1.07. Output directory: `/workspace/vein-qa/2026-12-28-1525/seraph-vein/`.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses. One console warning: `No available adapters.` One info message: `GPU ready backend=Gl present=AutoNoVsync format=Rgba8UnormSrgb`.

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 363,705 rAF frames)
- `avgFps`: **756.68** · `avgFrameMs`: **1.32 ms** (previous V11.8.0: 743.23 FPS, 1.35 ms)
- `p50`: **1.1 ms** · `p95`: **3.1 ms** · `p99`: **4.7 ms** · `max`: **19.0 ms**
- `p1LowFps`: **212.77** · median instantaneous FPS 909.09 · minimum instantaneous FPS 52.63
- **90 FPS budget (≤11.11 ms):** **99.9959%** (363,690 / 363,705; 15 frames over). Stored summary rounds this to 100%.
- **120 FPS budget (≤8.33 ms):** **99.9722%** (363,604 / 363,705; 101 frames over). Stored summary rounds this to 99.97%.
- **60 FPS budget (≤16.67 ms):** **99.9995%** (363,703 / 363,705; 2 frames over). Stored summary rounds this to 100%.
- **Stalls:** **0 >100 ms**, **0 >250 ms**
- **30-second windows (from browser init):** 700.08–794.47 FPS across all windows. Complete windows from 30 s through 450 s ranged from 711.03 to 794.47 FPS. Final partial window at 480 s: 731.49 FPS.
- Whole-session telemetry, including startup: 752.50 FPS average, max frame 69.8 ms during the first 30 s window (startup), no stalls >100 ms.

## Gameplay Coverage
- **Title:** `title.png` shows V11.9.0 and two menu options, `BEGIN DESCENT` and `CONTROLS AND ABILITIES`.
- **Rooms (3 unique, 16 transitions across 17 room visits):** NAVE GATE (0), DROWNED CLOISTER (1), SUNKEN SANCTUM (40), all in SUNKEN NAVE. The remaining 38 rooms of the 41-room campaign were not visited.
- **Stances:** All 3 used: VESPER BLADE, CHOIR HALBERD, PRISM TWIN-FANGS; 18 stance observations in poll order, cycling repeatedly.
- **Boss:** VESPER-PUPPET OF THE CHOIR present in SUNKEN SANCTUM in 4 poll windows (65.2–109.3 s, 231.3–273.3 s, 311.3–357.3 s, 485.3 s–end). Every boss poll showed HP 46. No boss defeat recorded. Boss HUD bar is visible and full in `midX.png` and `end.png`.
- **Menus:** Tab opened the Vein Map at 36.3 s (`mid1.png`, COMPLETION 1%). Escape closed the map and returned to unpaused play (`mid2.png`). Escape opened Pause at 40.4 s (`mid3.png`); Tab while paused left the game paused; Escape resumed. Late checks with M (446.9 s, `mid4.png`, COMPLETION 4%) and Escape (450.7 s) also opened and closed correctly.
- **Boundary events:** 21 harness "stuck" logs occurred only at x=11 (12) and x=2789 (9), the ends of the explored area, and the script reversed direction. No soft-lock or crash recorded. Final state: play, SUNKEN SANCTUM, HP 2/6, deaths 5, boss active at HP 46.

## Verification of v11.9.0 Changes
### BUG-1 (duplicate Pause QUALITY row) — fixed
Direct screenshot `seraph-vein/mid3.png` (video ~40.5 s) shows exactly 7 unique rows and no duplicate `QUALITY` row:
1. RESUME
2. CONTROLS AND ABILITIES
3. SERAPHIC RELICS
4. STANCE  VESPER BLADE
5. QUALITY  PERFORMANCE
6. AUDIO  100%
7. RETURN TO TITLE

### Deaths counter — verified in recorded samples
`deaths` started at 0 and increased by exactly 1 for each of 5 deaths, ending at 5. It never decreased, and every respawn retained the new value. Three deaths were polled in the `dead` state and recovered with R. Deaths 1 and 2 occurred entirely between polls and were first observed after respawn.

| Death | Last poll before death | Dead-state poll | First poll after respawn |
|---|---|---|---|
| 1 | 115.3 s, DROWNED CLOISTER, HP 1, deaths 0 | Not polled | 117.2 s, NAVE GATE, HP 6, **deaths 1** |
| 2 | 187.3 s, NAVE GATE, HP 1, deaths 1 | Not polled | 189.3 s, NAVE GATE, HP 6, **deaths 2** |
| 3 | 279.3 s, DROWNED CLOISTER, HP 1, deaths 2 | 281.3 s, DROWNED CLOISTER, HP 0, **deaths 3** | 283.3 s, NAVE GATE, HP 6, **deaths 3** (R pressed) |
| 4 | 375.3 s, NAVE GATE, HP 1, deaths 3 | 377.3 s, NAVE GATE, HP 0, **deaths 4** | 379.3 s, NAVE GATE, HP 6, **deaths 4** (R pressed) |
| 5 | 453.3 s, NAVE GATE, HP 1, deaths 4 | 455.3 s, NAVE GATE, HP 0, **deaths 5** | 457.3 s, NAVE GATE, HP 6, **deaths 5** (R pressed) |

The final state retained `deaths: 5`.

### Combat feedback
- **Floating popup:** `SERAPH STRIKE` labels are readable above the player in `verify/combat_71.5.png`, `verify/combat_163.8.png`, `verify/combat_240.3.png`, `verify/combat_349.3.png`, `midX.png`, and `end.png`. Zoomed crops of the label do not clearly show a separate drop shadow; the glyphs are white pixel text. Drop shadows on floating combat popups are **not clearly observed**.
- **Hit flash:** `seraph-vein/midX.png` (~249.3 s, SUNKEN SANCTUM, PRISM TWIN-FANGS) shows a bright white ring around VESPER-PUPPET OF THE CHOIR. The boss body inside the ring stays brown, so a white hit-flash disc is not visible. `verify/combat_240.3.png` shows a yellow ring around the same boss, which does not match a white hit flash. A brighter white hit-flash disc + ring on struck foes is **not confirmed**. Boss debug HP stayed 46, so these frames do not prove the boss was struck.
- **Not observed:** floating damage numbers, PARRY! / BREAK! callouts, and boss phase-2 pulse. The script logged repeated pogo attempts (jump, then Down+J); pogo sparks were not identified, and the video has no audio track so a chime cannot be checked. These unverified visuals are not counted as bugs.

## Bugs
None confirmed.

## Needs Design Review
None.
