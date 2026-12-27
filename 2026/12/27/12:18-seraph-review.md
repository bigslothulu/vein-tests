# Seraph Vein — QA Playtest Review (2026-12-27 12:18 EST)

**Status:** FAIL — 0 Critical, 2 Major, 0 Minor (1 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V10.0 THE TENTH CANTICLE` (**new build**; HTML Last-Modified Dec 27, 2026 11:48 EST, ETag `bdf1d4a9…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 480.1s scripted loop / 497.3s recording). This fire started 8 min late, so the loop was shortened to 8 minutes.
**Video:** `2026/12/27/12:18-seraph.mp4` (29.4 MB, 12,433 frames, 25 fps, 960×540, 497.32s)
**Coverage:** ~6.6 min of real gameplay (01:42–08:16). The first ~1:34 was stuck on the title screen (see bug 1).

## Perf & Stability
- **FPS:** avg **47.75** | min 2.61 | p5 29.94 | median **59.88**. Per-30s windows ranged 43.8–50.3.
- **Verified fix:** the flat ~30 FPS from V9.0 (10:15 EST: median 30.03) is gone.
- **Stalls (>250ms):** 1 (383ms at startup).
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 245 polls.
  - Screens seen: `title`, `play`, `map`, `pause`.
  - All 3 stances seen.
  - Deaths: 0. Abilities: none. Bosses: none.

## Visual & Gameplay Verification
- **Title:** shows `V10.0 THE TENTH CANTICLE` with `BEGIN DESCENT` highlighted (`title.png`).
- **HUD:** now shows the room as well as the biome (`SUNKEN NAVE × PILGRIM CLOISTER`). This addresses the 10:15 EST "rooms hard to tell apart" note.
- **New NPCs:** `SISTER VESPERA`, `BLIND BELL-FOUNDER` and `CINDER-MERCHANT KAEL` appear with an `E SPEAK · K CRUCIBLE` prompt (`midX.png`, `end.png`).
- **Map / pause** (late test, 07:32 / 07:36): legible and dimmed, with `RESUME` highlighted by default. The map shows a `0 ROUTE` key prompt, which may be a placeholder for a button glyph (awareness only).
- No flicker, black frames or broken shaders. Labels for NPCs off-screen are cut off at the screen edge as expected.

## Bug Repro Packs

### 1. Title menu ignores clicks on `BEGIN DESCENT` for ~1.5 minutes — Major
- **Build / Commit / Seed:** `V10.0 THE TENTH CANTICLE` | Seed not shown
- **Steps to Reproduce:**
  1. Load `https://seraph-vein.apps.grok.bot` at `960×540` and wait for the title menu (00:08).
  2. Left-click `BEGIN DESCENT` at (410, 204). Retry the click repeatedly.
  3. Optionally press `Tab`, `M` and `Escape` in between.
- **Expected vs. Actual:**
  - Expected: the first click starts the run, as it did on V8.0 and V9.0 with the same harness and coordinates.
  - Actual: debug `screen` stayed `title` through 3 start clicks (00:08, 00:10, 00:13), 24 recovery clicks (00:47–01:38) and the key presses. There was no highlight movement or other visual feedback.
  - Gameplay was first detected at 01:42, in `PILGRIM CLOISTER`, after the test pressed `ArrowRight` + `Space` at 01:40. The exact input that started the run is unknown.
  - This blocks a new player at the very start. It may be related to the open title hover/keyboard lock first seen at 06:19 EST.
- **Evidence:** `2026/12/27/12:18-seraph.mp4` (00:08–01:42), `/workspace/vein-qa/2026-12-27-1210/seraph-vein/title.png`, `seraph-run.out` (`after-start state=title`, 24× `title-recover`)

### 2. Player bounces back and forth between `NAVE GATE` and `PILGRIM CLOISTER` at the doorway — Major (Needs Design Review)
- **Build / Commit / Seed:** `V10.0 THE TENTH CANTICLE` | Seed not shown
- **Steps to Reproduce:**
  1. Start a run and go to `PILGRIM CLOISTER`.
  2. Move left through the doorway into `NAVE GATE`, then keep moving, jumping and dashing near the doorway.
- **Expected vs. Actual:**
  - Expected: one transition per doorway crossing, with room to move away from the door after arriving.
  - Actual: the player repeatedly moved from `PILGRIM CLOISTER` into `NAVE GATE` (recorded at `x` ≈ 420) and returned to the left side of `PILGRIM CLOISTER` 2–4 seconds later.
  - Debug shows 20 transitions between just these two rooms in ~4.6 minutes (02:26–07:04), often 2–4s apart: 02:26–02:30, 03:02–03:10, 04:20–04:44, 05:20–05:22 and 06:32–07:04.
  - The run never reached any other room. The scripted input may simply hug the doorway, but the repeated rapid returns could be a transition-loop bug, so it needs a design call.
- **Evidence:** `2026/12/27/12:18-seraph.mp4` (02:25–02:44, 06:12–07:20), `/workspace/vein-qa/2026-12-27-1210/seraph-vein/f_150.png`, `f_152.png`, `telemetry.json` (`roomsVisitedInOrder`)

## Notes
- Recording started 12:18 EST. No rerun: 6.6 min of gameplay is over the 5-minute threshold.
- No source files were modified.
