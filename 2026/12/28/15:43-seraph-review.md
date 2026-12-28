# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 15:43 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Needs Design Review:** 0
**Performance:** 90 FPS and 120 FPS targets met with large headroom (770.43 FPS avg, 99.9792% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** https://seraph-vein.apps.grok.bot
- **Build:** V11.10.0 THE QUILL OF SERAPHIM (title screen, `title.png`). Commit `40ab93139a53720b1b36a4c4cd6bb360b13d92be` as stated in the release announcement; telemetry does not record a commit.
- **Seed:** VEIN51A7
- **Assets:** Root `/seraph_vein_bg.wasm` ETag `W/"9c1a946ab356c9fbaba694a8351484a3"` and root `/seraph_vein.js` ETag `W/"7af53d27177f211bd3afc7aa98feca96"`. Both differ from v11.9.0 (`49a5aca4…` / `effe83da…`). Responses loaded during the run matched these live ETags. Asset last-modified 2026-12-28 15:43:38–15:43:39 EST.
- **Recording Start (ET):** 2026-12-28 15:43:48 EST. Browser context closed at 15:52:03 EST.
- **Active Gameplay Duration:** 480.34 s (8 min 0.3 s), video 9.1 s to 489.4 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 25 fps, 490.960 s, 12,274 frames, 14,604,740 bytes, no audio track.
- **Harness:** Headless Chromium, native 960×540 canvas and viewport, device scale 1, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Load average before start: 1.17, 1.97, 3.05. Output directory: `/workspace/vein-qa/2026-12-28-1543/seraph-vein/`.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses. One console warning: `No available adapters.` One info message: `GPU ready backend=Gl present=AutoNoVsync format=Rgba8UnormSrgb`.

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 370,069 rAF frames)
- `avgFps`: **770.43** · `avgFrameMs`: **1.30 ms** (previous V11.9.0: 756.68 FPS, 1.32 ms)
- `p50`: **1.1 ms** · `p95`: **2.9 ms** · `p99`: **4.4 ms** · `max`: **22.4 ms**
- `p1LowFps`: **227.27** · median instantaneous FPS 909.09 · minimum instantaneous FPS 44.64
- **90 FPS budget (≤11.11 ms):** **99.9970%** (370,058 / 370,069; 11 frames over). Stored summary rounds this to 100%.
- **120 FPS budget (≤8.33 ms):** **99.9792%** (369,992 / 370,069; 77 frames over). Stored summary rounds this to 99.98%.
- **60 FPS budget (≤16.67 ms):** **99.9997%** (370,068 / 370,069; 1 frame over). Stored summary rounds this to 100%.
- **Stalls:** **0 >100 ms**, **0 >250 ms**
- **30-second windows (from browser init):** 710.48–795.99 FPS across all windows. Complete windows from 30 s through 450 s ranged from 719.62 to 795.99 FPS. Final partial window at 480 s: 738.14 FPS.
- Whole-session telemetry, including startup: 766.07 FPS average, max frame 69.3 ms during the first 30 s window (startup), no stalls >250 ms.

## Gameplay Coverage
- **Title:** `title.png` shows V11.10.0 and two menu options, `BEGIN DESCENT` and `CONTROLS AND ABILITIES`.
- **Rooms (3 unique, 16 transitions across 17 room visits):** NAVE GATE (0), DROWNED CLOISTER (1), SUNKEN SANCTUM (40), all in SUNKEN NAVE. The remaining 38 rooms of the 41-room campaign were not visited.
- **Stances:** All 3 used: VESPER BLADE, CHOIR HALBERD, PRISM TWIN-FANGS; 20 stance changes in poll order, cycling repeatedly.
- **Boss:** VESPER-PUPPET OF THE CHOIR present in SUNKEN SANCTUM in 3 poll windows (69.1–109.1 s, 253.1–319.2 s, 371.2–459.2 s; 108 boss polls). Boss HP seen: 46 and 45, so the boss took damage. No boss defeat recorded. Boss HUD bar is visible in `verify/f_80.0.png` and `verify/f_262.0.png`.
- **Combat:** `SERAPH STRIKE` labels visible in `verify/f_46.6.png`, `verify/f_49.3.png`, `verify/f_52.0.png`, `verify/f_61.3.png`, `verify/f_262.0.png`, and `midX.png`. Player HP drops recorded in all 3 rooms, including boss hits (72.1 s, 103.1 s, 253.1 s, 257.1 s, 405.2 s, 441.2 s).
- **Menus:** Tab opened the Vein Map at 36.2 s (`mid1.png`, COMPLETION 1%). Escape closed the map and returned to unpaused play (`mid2.png`). Escape opened Pause at 40.3 s (`mid3.png`); Tab while paused left the game paused; Escape resumed. Late checks with M (447.3 s, `mid4.png`, COMPLETION 4%) and Escape (451.0 s) also opened and closed correctly.
- **Boundary events:** 27 harness "stuck" logs occurred only at x=11 (12) and x=2789 (15), the ends of the explored area, and the script reversed direction. No soft-lock or crash recorded. Final state: play, NAVE GATE, HP 6/6, deaths 4, stance CHOIR HALBERD.

## Verification of v11.10.0 Changes
### Player silhouette
Inspected full frames plus nearest-neighbor zooms of the player cropped from those same frames (no extra video frames extracted).
- **Layered feathered wings:** Visible. Pale feather shapes trail behind the body while running (`verify/f_46.6.png`, `verify/f_52.0.png`, `verify/f_61.3.png`). In the airborne frame `verify/f_49.3.png` and the airborne boss-room frame `verify/f_262.0.png`, pale wing shapes sit lower and spread beside/below the body, consistent with wings flaring on jump. Tucking specifically while running versus flaring is a pose difference between these stills, not a measured animation.
- **Crimson scarf:** Visible as a red/crimson cloth trailing behind the wing or body in `verify/f_46.6.png`, `verify/f_52.0.png`, `verify/f_61.3.png`, `verify/f_262.0.png`, and at the right edge in `verify/f_80.0.png`.
- **5-segment cloak:** A dark cloak body is visible, but individual cloak segments cannot be counted at this sprite size. **Not confirmed as 5 segments.**
- **Velocity-tilted halo:** A white halo ring is visible above the head in every inspected player frame. A tilt is **not clearly observed**.
- **Carried stance weapon:** Visible. A pale blade is held in VESPER BLADE frames (`f_46.6`, `f_49.3`, `f_52.0`, `f_262.0`). A yellow halberd is held in the CHOIR HALBERD frame (`f_61.3`). PRISM TWIN-FANGS: the player is clipped by the right edge in `f_80.0`, so the twin-fang weapons are **not clearly observed**. `midX.png` shows PRISM TWIN-FANGS with small pale weapon shapes at the player's side.
- **Cyan-gold dash afterimages:** **Not observed.** The dash-input frame `verify/f_52.0.png` shows no afterimage. Debug state reported `phaseDash: false` for the whole run, so the dash ability was not unlocked and dash afterimages could not be exercised.
- **Landing dust, skid dust, wall-slide sparks:** **Not observed** in the 6 sampled frames. `wallCling` also stayed false. Squash-and-stretch, short-hop cut, apex hang, and turnaround skid are motion behaviors that still frames cannot confirm.

### 7-row Pause menu — no regression
Direct screenshot `seraph-vein/mid3.png` (video ~40.3 s) shows exactly 7 unique rows and no duplicate `QUALITY` row:
1. RESUME
2. CONTROLS AND ABILITIES
3. SERAPHIC RELICS
4. STANCE  VESPER BLADE
5. QUALITY  PERFORMANCE
6. AUDIO  100%
7. RETURN TO TITLE

### Deaths counter — no regression
`deaths` started at 0 and increased by exactly 1 for each of 4 deaths, ending at 4. It never decreased, and every respawn retained the new value. Two deaths were detected in the `dead` state by the harness and recovered with R (223.4 s and 325.4 s).

| Death | Last poll before death | Dead-state evidence | First poll after respawn |
|---|---|---|---|
| 1 | 115.1 s, DROWNED CLOISTER, HP 1, deaths 0 | Not polled | 117.0 s, NAVE GATE, HP 6, **deaths 1** |
| 2 | 221.1 s, DROWNED CLOISTER, HP 1, deaths 1 | 223.1 s, DROWNED CLOISTER, HP 0, **deaths 2**; R pressed 223.4 s | 225.1 s, NAVE GATE, HP 6, **deaths 2** |
| 3 | 325.1 s, DROWNED CLOISTER, HP 1, deaths 2 | Harness saw `dead` at 325.4 s; R pressed, back to play by 326.8 s | 327.1 s, NAVE GATE, HP 6, **deaths 3** |
| 4 | 469.2 s, DROWNED CLOISTER, HP 1, deaths 3 | Not polled | 471.2 s, NAVE GATE, HP 6, **deaths 4** |

The final state retained `deaths: 4`.

## Bugs
None confirmed.

## Needs Design Review
None.

## Evidence
- `/workspace/vein-qa/2026-12-28-1543/seraph-vein/title.png`
- `/workspace/vein-qa/2026-12-28-1543/seraph-vein/mid3.png`
- `/workspace/vein-qa/2026-12-28-1543/verify/f_46.6.png` (running, VESPER BLADE)
- `/workspace/vein-qa/2026-12-28-1543/verify/f_49.3.png` (airborne, VESPER BLADE)
- `/workspace/vein-qa/2026-12-28-1543/verify/f_61.3.png` (CHOIR HALBERD)
- `/workspace/vein-qa/2026-12-28-1543/seraph-vein/playtest.mp4`
