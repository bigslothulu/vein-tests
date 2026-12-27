# Seraph Vein — QA Playtest Review (2026-12-27 18:13 EST)

**Status:** FAIL — 0 Critical, 1 Major, 0 Minor (1 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V11.2.0 THE QUILL OF SERAPHIM` (title text; was V11.1.0 at 16:15 — new `seraph_vein_bg.wasm` ETag `14d839b2…`, HTML ETag `5caec0f6…` last-modified 23:07:57 UTC) | Seed: `72ZLBN58` (from `__GAME_DEBUG__`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, canvas backing 800×450, 480.5s scripted loop / 491.3s recording)
**Video:** `2026/12/27/18:13-seraph.mp4` (35.5 MB, 960×540, 491.3s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:10).

## Perf & Stability
- **FPS:** avg **51.64** | min 6.67 | p5 29.94 | median 59.88. Per-30s windows 45.5–54.7.
- **Stalls (>250ms):** 0 (max frame 150ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 246 polls.
  - Screens seen: `title`, `play`, `map`, `pause`, `dead`.
  - Rooms (4): `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL` (30 room entries).
  - Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
  - Boss: `VESPER-PUPPET OF THE CHOIR` (`SUNKEN SANCTUM`). Abilities: none unlocked.

## What Worked
- **Title → gameplay:** first click on `BEGIN DESCENT` started the run (`screen=play` at 00:09).
- **Map / pause:** opened and closed cleanly early (map 00:34–00:36, pause 00:38–00:41) and late (map 07:26–07:28, pause 07:30–07:32). `Tab` while paused kept pause open; `Escape` while map open returned to `play`.
- **Deaths / respawn:** `videoReview` counted 5 `FALLEN` cards (02:35, 03:43, 07:55 boss projectiles in `SUNKEN SANCTUM`; 05:49 `DROWNED CLOISTER`; 06:30 hazard in `SINGING WELL`). Every `R` respawn returned to `play`.
- **Deaths counter (Minor from 16:15): verified fixed** in V11.2.0 — `getState().deaths` = 9 at end, matching `archivist.deaths` = 9 (was stuck at 0 in V11.1.0).
- **Event text seen:** `FLOOD SEAL BROKEN · CHANDELIER FALLS`, `SANCTUM ASTROLABE · GRAVITY FOLDS` (01:39, 04:25), `CONCLAVE TURF WAR · TWO SERAPHS SHARE THIS CHAMBER`, `SERAPH STRIKE`, `BLOOD-ECLIPSE` HUD tag from 03:06.
- No smeared/ghosted geometry seen during `GRAVITY FOLDS` this run (the 16:15 smear did not reproduce on camera).

## Awareness (not counted)
- **05:49 death in `DROWNED CLOISTER`:** `videoReview` reports an instant `FALLEN` on landing on a right-side platform with no visible cause. Not frame-verified.

## Bug Repro Packs

### 1. Camera zooms far out in `DROWNED CLOISTER` during `CONCLAVE TURF WAR`, shrinking the player and geometry to a few pixels — Major (Needs Design Review)
- **Build / Commit / Seed:** `V11.2.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and go right from `NAVE GATE` into `DROWNED CLOISTER`.
  2. Keep moving right with jumps while the `CONCLAVE TURF WAR` banner is up (03:59, 06:03).
  3. Watch the camera.
- **Expected vs. Actual:**
  - Expected: the camera stays at normal play zoom and keeps the player readable.
  - Actual: the view pulls out to show the whole room under a grey wash; the player, enemies and platforms shrink to a few pixels and the HUD text is tiny (03:59–04:11 and 06:03–06:20). It ends with `CONCLAVE TURF WAR · GRAVITY ALIGNED` (04:11, 06:03). Debug polls confirm `roomName = DROWNED CLOISTER`, `screen = play` during both windows.
  - May be an intended overview shot, but it hides hazards for 10–17s, so it needs a design call.
- **Evidence:** `2026/12/27/18:13-seraph.mp4` (03:59–04:11, 06:03–06:20); frames `/workspace/vein-qa/2026-12-27-1810/seraph-vein/f_242.png`, `f_366.png`
