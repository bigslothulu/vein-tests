# Seraph Vein — QA Playtest Review (2026-12-27 14:14 EST)

**Status:** FAIL — 0 Critical, 1 Major, 2 Minor (2 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V11.0 THE QUILL OF SERAPHIM` (**new title** since V10.0; HTML Last-Modified Dec 27, 2026 13:16 EST, ETag `bdf1d4a9…`) | Seed: `72ZLBN58` (from `__GAME_DEBUG__`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, canvas backing 800×450, 482.5s scripted loop / 493.8s recording)
**Video:** `2026/12/27/14:14-seraph.mp4` (31.4 MB, 12,345 frames, 25 fps, 960×540, 493.8s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:13).

## Perf & Stability
- **FPS:** avg **44.75** | min 3.53 | p5 29.94 | median 59.88. Per-30s windows ranged 39.3–49.4.
- **Stalls (>250ms):** 1 (283ms at startup).
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 247 polls.
  - Screens seen: `title`, `play`, `map`, `pause`, `dead`.
  - Rooms (5): `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SALT CRYPT`, `SINGING WELL` (31 room entries).
  - Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
  - Boss: `VESPER-PUPPET OF THE CHOIR` met 6 times in `SUNKEN SANCTUM` (boss HP stayed 46 every time).
  - Abilities: none unlocked.

## Verified Fixes Since V10.0
- **Title menu click:** fixed. The first click on `BEGIN DESCENT` started the run (debug `screen=play` at 00:09). The 12:18 run was stuck on the title for ~1.5 min.
- **Doorway bounce:** not seen. The run reached 5 rooms instead of looping between two.

## Visual & Gameplay Verification (`videoReview` + extracted frames)
- **Title:** `V11.0 THE QUILL OF SERAPHIM` (00:01).
- **Map / pause:** opened and closed cleanly early (00:34 / 00:39) and late (07:26 / 07:30). Each closed back to `play`.
- **Deaths:** 7 `FALLEN` screens (01:21, 02:09, 03:09, 03:44, 05:20, 05:53, 07:37). Causes were boss projectiles and contact in `SUNKEN SANCTUM`, hazards in `SALT CRYPT`, and spikes in `DROWNED CLOISTER`. All respawned with `R` at `NAVE GATE`.
- **New event text:** `SANCTUM ASTROLABE · GRAVITY FOLDS` / `GRAVITY RESTORED` (camera rotates; 02:43, 03:59, 07:52), `FLOOD SEAL BROKEN · CHANDELIER FALLS` and `MIRROR-ARCH · NO LOAD SCREEN`.
- **Death in `SINGING WELL` at ~04:19:** HP fell 3 → 1, then the player was back at `NAVE GATE` with full HP. The harness detected `dead` at 04:20, but `videoReview` saw no `FALLEN` card. It may have been very short (awareness only).
- **Readability:** `videoReview` reports that the pause and title backgrounds are not dimmed. I did not confirm this with an extracted frame (awareness only).

## Bug Repro Packs

### 1. Boss and particles smear or ghost across the screen in `SUNKEN SANCTUM` — Major (Needs Design Review)
- **Build / Commit / Seed:** `V11.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and go right from `NAVE GATE` through `DROWNED CLOISTER` into `SUNKEN SANCTUM`.
  2. Fight `VESPER-PUPPET OF THE CHOIR` until `GRAVITY FOLDS` → `GRAVITY RESTORED` happens.
- **Expected vs. Actual:**
  - Expected: each frame clears, so the boss and projectiles draw once.
  - Actual: the boss sprite and projectile particles leave stacked copies or trails across the screen, and the arena looks smeared (03:03–03:09, 05:48–05:53).
  - This could be an intended afterimage effect, but it hides projectiles during a fight, so it needs a design call.
- **Evidence:** `2026/12/27/14:14-seraph.mp4` (03:03–03:09, 05:48–05:53), `/workspace/vein-qa/2026-12-27-1410/seraph-vein/f_185.png`

### 2. Debug `deaths` counter stays at 0 after 7 deaths — Minor
- **Build / Commit / Seed:** `V11.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and die (for example, to the boss in `SUNKEN SANCTUM`).
  2. Press `R` to respawn, then read `window.__GAME_DEBUG__.getState().deaths`.
- **Expected vs. Actual:**
  - Expected: `deaths` goes up by one per death.
  - Actual: `deaths` was 0 in all 247 polls, including on `screen=dead` (02:09, 05:22, 07:37). The archivist block in the same state reported `deaths: 10`.
  - Any medal, split or quest that reads this counter may be wrong.
- **Evidence:** `/workspace/vein-qa/2026-12-27-1410/seraph-vein/telemetry.json` (`debugGlobals.deathsSeen = [0]`, `fullEndState.archivist.deaths = 10`)

### 3. Player pinned at the right edge of `DROWNED CLOISTER` during `GRAVITY FOLDS` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V11.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Enter `DROWNED CLOISTER` and trigger `GRAVITY FOLDS` (07:52).
  2. Hold `ArrowRight` with jumps.
- **Expected vs. Actual:**
  - Expected: the player can keep moving, or a room exit is reachable while gravity is flipped.
  - Actual: the player runs along the flipped ceiling (debug `y` ≈ 17) to `x=3189`. There the player stays against the wall with `vx=0` from 07:58 until the recording ends at 08:13.
  - `videoReview` called this a soft-lock, but only ~5s of input were left, so it is not confirmed. It may be the room's normal right boundary.
- **Evidence:** `2026/12/27/14:14-seraph.mp4` (07:52–08:13), `/workspace/vein-qa/2026-12-27-1410/seraph-vein/f_478.png`, `telemetry.json` (`polls` 477.9–492.3s)

## Notes
- Recording started 14:14 EST. No rerun: 8.0 min of gameplay is over the 5-minute threshold.
- No source files were modified.
