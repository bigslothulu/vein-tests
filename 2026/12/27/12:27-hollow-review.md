# Hollow Vein — QA Playtest Review (2026-12-27 12:27 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.5 THE SUNKEN BELL` (**new build** since `3.4`; HTML Last-Modified Dec 27, 2026 12:01 EST, ETag `646135fd…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 483.0s scripted loop / 493.8s recording). This fire started 8 min late, so the loop was shortened to 8 minutes.
**Video:** `2026/12/27/12:27-hollow.mp4` (7.7 MB, 12,345 frames, 25 fps, 960×540, 493.8s)

## Perf & Stability
- **FPS:** avg **56.84** | min 2.14 | p5 **59.52** | median 59.88. Best p5 so far (3.4 had p5 30.03).
- **Stalls (>250ms):** 1 (467ms at startup).
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 245 polls.
  - Modes seen: `title`, `play`, `dead`, `pause`.
  - Rooms (6): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, and the new `CISTERN OF THE DROWNED CHOIR` (26 transitions).
  - Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`.
  - Deaths: 5, all with visible causes, all respawned with `R`.

## Verified Fixes Since `3.4`
- **Stacked NPC dialogue:** fixed. Shrine dialogue lines replace each other cleanly (00:22–00:25).
- **HUD text over geometry:** fixed. The bottom-right form/hint text now has a dark backing panel (`midX.png`, `f_166.png`).
- **Map dimming:** `CARTOGRAPHER'S PARCHMENT` now dims the scene behind it (`mid4.png`, 07:28). The pause background still looks undimmed (07:24) — awareness only.

## Visual & Gameplay Verification (`videoReview` + extracted frames)
- **Start:** title `3.5 THE SUNKEN BELL` → `Enter` → `play` at 00:09.
- **Camera:** keeps the player in view, with a close pass to the top-right edge on a tether swing at 07:08.
- **Deaths:** green hazard orb in `CISTERN` (03:43, 06:28), floor spikes in `ROOT CROSSING` (03:53, 04:58), bottomless pit in `SPORE GALLERY` (04:21). All are readable hazards.
- **`CISTERN OF THE DROWNED CHOIR`:** a sparse room with a thin floor line and colored orbs. During dashes/parries at 03:22–03:26 and 08:05, a large white/cyan ring draws around the player (`f_203.png`). It looks like ability VFX; noting it only.
- **Text:** `BELLS GOLD` on the map footer may be missing an icon (awareness only).

## Bug Repro Packs

### 1. New bottom-right HUD panel hides the player — Minor
- **Build / Commit / Seed:** `3.5 THE SUNKEN BELL` | Seed not shown
- **Steps to Reproduce:**
  1. Play into `DASH CHASM` or `ROOT CROSSING`.
  2. Walk to the bottom-right of the screen.
- **Expected vs. Actual:**
  - Expected: the HUD never covers the player.
  - Actual: the panel covers the lower part of the player in `ROOT CROSSING` at 01:40 and in `CISTERN OF THE DROWNED CHOIR` at the end (`end.png`, 08:13).
  - Possible fix directions: fade the panel when the player is behind it, or move it out of the playfield.
- **Evidence:** `2026/12/27/12:27-hollow.mp4` (01:40, 08:13), `/workspace/vein-qa/2026-12-27-1210/hollow-vein/hud-0140.png`, `/workspace/vein-qa/2026-12-27-1210/hollow-vein/end.png`

## Not Verified
- **Shrine loadout:** The only logged `Enter` press during gameplay was at 00:27, after the player had moved into `SPORE GALLERY`. At 03:46 the player was dead in `CISTERN OF THE DROWNED CHOIR`. This run doesn't establish whether the loadout opens correctly at the shrine.

## Notes
- Recording started 12:27 EST; ~8.0 min of real gameplay (00:09–08:13).
- No source files were modified.
