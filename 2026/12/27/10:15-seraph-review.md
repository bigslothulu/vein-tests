# Seraph Vein — QA Playtest Review (2026-12-27 10:15 EST)

**Status:** FAIL — 0 Critical, 1 Major, 3 Minor (3 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V9.0 THE LIVING APOCRYPHA` (**new build**; HTML Last-Modified Dec 27, 2026 09:18 EST, ETag `7cb547fb…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 546.6s scripted loop / 557.6s recording). Started by clicking `BEGIN DESCENT`, cursor parked at (950, 530).
**Video:** `2026/12/27/10:15-seraph.mp4` (28.0 MB, 13,940 frames, 25 fps, 960×540, 557.6s)
**Note:** this fire started 5 minutes late (recording 10:15 EST instead of 10:10).

## Perf & Stability
- **FPS:** avg **29.96** | min 3.53 | p5 14.99 | median **30.03** (08:10 EST run on V8.0, same harness: avg 34.80, median 59.52)
- **FPS per 30s window:** 29.6, 26.6, 30.2, 32.4, 31.7, 28.7, 33.1, 29.8, 31.4, 29.8, 29.1, 30.5, 29.8, 30.9, 29.9, 28.6, 29.4, 26.7, 32.0 — consistently ~30
- **Stalls (>250ms):** 2 (283ms at startup, 267ms at ~07:23); one additional 250ms frame at ~08:36
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 279 polls. Screens: `title`, `play`, `map`, `pause`, `dead`. Stances: all 3. 168 explore steps, 14 direction flips. Deaths: 4 (all respawned with `R`). Abilities: none unlocked. Bosses: none.

## Visual & Gameplay Verification
- **Title:** `V9.0 THE LIVING APOCRYPHA`; new menu entry `INFINITE OSSUARY` (`title.png`). Click on `BEGIN DESCENT` → `play` in `NAVE GATE` at 00:10.
- **Rooms (debug):** `NAVE GATE` → `DROWNED CLOISTER` (00:56) → `SINGING WELL` (01:10) → `NAVE GATE` (01:32) → … → `TIDE GALLERY` (02:54) → `RELIQUARY OF THE PRISM` (03:06–03:46) → `TIDE GALLERY` → `DROWNED CLOISTER` → `NAVE GATE`; 23 transitions, 5 distinct rooms. The 08:10 EST gravity-fold confinement **did not recur** — the player kept moving between rooms all run.
- **Map / pause:** `VEIN MAP` (00:36, 08:32) and `PAUSED` (00:40, 08:36) are legible and dimmed; `RESUME` highlighted by default; `Tab` while paused stays paused; every overlay check ended in `play`.
- **HUD:** new `VERNAL BLOOM` line under the stance/eclipse tags (`SOLAR DAWN`, `GILDED VESPERS`, `BLOOD-ECLIPSE`).
- Full-screen red/orange washes at 00:47, 01:25, 01:57, 02:35, 02:57 line up with eclipse-phase changes; read as intentional style.
- **Not retested:** title keyboard/mouse-hover lock (bypassed by clicking).

## Bug Repro Packs

### 1. Frame rate around 30 FPS on the new build (half the previous median) — Major (Needs Design Review)
- **Build / Commit / Seed:** `V9.0 THE LIVING APOCRYPHA` | Seed not shown
- **Steps to Reproduce:**
  1. Launch Chromium with `--use-gl=angle --use-angle=swiftshader` at `960×540`.
  2. Load `https://seraph-vein.apps.grok.bot`, click `BEGIN DESCENT`, and play normally for several minutes.
  3. Sample `requestAnimationFrame` deltas.
- **Expected vs. Actual:** Expected the ~60 FPS median of V8.0 (59.52 at 08:10 EST). Actual: median 30.03 FPS, median frame delta 33.3ms, every 30s window between 26.6 and 33.1 FPS. The flat ~30 looks like a new frame cap or a heavier per-frame cost in V9.0. If the 30 FPS cap is intended, this is not a bug.
- **Evidence:** `2026/12/27/10:15-seraph.mp4` (whole run), `/workspace/vein-qa/2026-12-27-1010/seraph-vein/telemetry.json` (`fps`, `fpsBy30sWindow`)

### 2. "CONCLAVE TURF WAR" banner is drawn twice, stacked — Minor
- **Build / Commit / Seed:** `V9.0 THE LIVING APOCRYPHA` | Seed not shown
- **Steps to Reproduce:**
  1. Start a run and travel `NAVE GATE` → `DROWNED CLOISTER` → `SINGING WELL` → `TIDE GALLERY` → `RELIQUARY OF THE PRISM` and back toward `NAVE GATE`.
  2. Watch the top-center banner when the `TWO SERAPHS SHARE THIS CHAMBER` event fires (~03:55).
- **Expected vs. Actual:** Expected one banner. Actual: two `CONCLAVE TURF WAR` lines are stacked directly above one another (03:55–04:05), with the upper line smaller and orange and the lower line larger and white.
- **Evidence:** `2026/12/27/10:15-seraph.mp4` (03:55), `/workspace/vein-qa/2026-12-27-1010/seraph-vein/f_235.png`

### 3. Deaths with no visible cause, twice at the right edge of `SINGING WELL` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V9.0 THE LIVING APOCRYPHA` | Seed not shown
- **Steps to Reproduce:**
  1. Go `NAVE GATE` → `DROWNED CLOISTER` → `SINGING WELL`.
  2. Hold `ArrowRight` with jumps and attacks until the player is against the right wall (x = 1269).
- **Expected vs. Actual:** Expected damage to come from a readable enemy or hazard. Actual: the player died at x = 1269 in `SINGING WELL` at 02:42 and again at 06:16 (debug HP fell to 0 while pressed against the wall; the harness logged "stuck x=1269"). Two more deaths in `DROWNED CLOISTER` (05:28, 08:56). videoReview saw no enemy, projectile or hazard on-screen for any of them. This may be intended (an invisible hazard or eclipse-phase damage), so it needs a design call.
- **Evidence:** `2026/12/27/10:15-seraph.mp4` (02:38–02:44, 06:12–06:18, 05:28, 08:56), `/workspace/vein-qa/2026-12-27-1010/seraph-vein/death-0241.png`, `telemetry.json` polls

### 4. `SUNKEN NAVE` rooms are hard to tell apart on screen — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V9.0 THE LIVING APOCRYPHA` | Seed not shown
- **Steps to Reproduce:**
  1. Compare frames in `NAVE GATE` (00:12), `SINGING WELL` (01:15), `TIDE GALLERY` (03:00) and `RELIQUARY OF THE PRISM` (03:20).
- **Expected vs. Actual:** Expected each room to look clearly different. Actual: they share the same arches, pillars and crystal set, and the HUD shows only the biome (`SUNKEN NAVE`), never the room name. videoReview read the whole run as "never leaving the first room" (a possible camera/render desync). Extracted frames do show different platform layouts, and the same `SINGING WELL` frame looked identical on V8.0, so this is a readability/design question, not a confirmed render bug. There is also a short 90° screen-rotation moment with gray empty borders around the playfield at 02:47–02:50 (`GRAVITY FOLDS`).
- **Evidence:** `/workspace/vein-qa/2026-12-27-1010/seraph-vein/f_12.png`, `f_75.png`, `f_180.png`, `f_200.png`; video 02:47–02:50

## Notes
- Recording started 10:15 EST; ~9.1 minutes of real gameplay (00:10–09:17). No source files were modified.
