# Seraph Vein — QA Playtest Review (2026-12-27 16:15 EST)

**Status:** FAIL — 0 Critical, 1 Major, 1 Minor (1 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V11.1.0 THE QUILL OF SERAPHIM` (title text; was V11.0 at 14:14 — new `seraph_vein_bg.wasm` ETag `541df05c…`, HTML ETag `bdf1d4a9…` unchanged) | Seed: `72ZLBN58` (from `__GAME_DEBUG__`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, canvas backing 800×450, 480.1s scripted loop / 490.8s recording)
**Video:** `2026/12/27/16:15-seraph.mp4` (32.95 MB, 960×540, 490.8s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:10).

## Perf & Stability
- **FPS:** avg **48.29** | min 3.53 | p5 29.94 | median 59.88. Per-30s windows 42.1–53.2.
- **Stalls (>250ms):** 1 (283ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 246 polls.
  - Screens seen: `title`, `play`, `map`, `pause`, `dead`.
  - Rooms (5): `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SALT CRYPT`, `SINGING WELL` (33 room entries).
  - Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
  - Boss: `VESPER-PUPPET OF THE CHOIR` (`SUNKEN SANCTUM`). Abilities: none unlocked.

## What Worked
- **Title → gameplay:** first click on `BEGIN DESCENT` started the run (`screen=play` at 00:09).
- **Map / pause:** opened and closed cleanly early (00:34 / 00:38–00:43) and late (07:26 / 07:30). `Tab` while paused kept pause open; `Escape` while map open returned to `play`.
- **Deaths / respawn:** harness detected 8 deaths (01:16, 01:54, 02:28, 03:41, 04:19, 05:08, 06:03, 07:22); `videoReview` counted 9 `FALLEN` cards. Causes: mostly boss projectiles in `SUNKEN SANCTUM`, plus hazards in `DROWNED CLOISTER`. Every `R` respawn returned to `NAVE GATE` in `play`.
- **Event text seen:** `FLOOD SEAL BROKEN · CHANDELIER FALLS`, `SANCTUM ASTROLABE · GRAVITY FOLDS` / `GRAVITY RESTORED`, `MIRROR-ARCH · NO LOAD SCREEN` (`SALT CRYPT`), boss card `SIX GOLDEN TENDONS HOLD THE CHOIR`.
- **Left wall of `NAVE GATE`:** player stops at `x=11` (03:06, 05:19, 06:55) — normal boundary.

## Awareness (not counted)
- `videoReview` reports a single-frame full-red flicker when entering `DROWNED CLOISTER` (02:06, 04:29, 05:39, 06:15). Not confirmed with an extracted frame.
- From ~03:09 a `BLOOD-ECLIPSE` state puts a heavy red/brown filter over the screen, lowering contrast for the rest of the run (Needs Design Review for readability).

## Bug Repro Packs

### 1. `GRAVITY FOLDS` in `DROWNED CLOISTER` smears the room, then most geometry disappears until `GRAVITY RESTORED` — Major (Needs Design Review)
- **Build / Commit / Seed:** `V11.1.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and go right from `NAVE GATE` into `DROWNED CLOISTER`.
  2. Keep moving right with jumps until `SANCTUM ASTROLABE · GRAVITY FOLDS` triggers (07:51).
  3. Watch the screen until `GRAVITY RESTORED` (08:03).
- **Expected vs. Actual:**
  - Expected: the camera rotates and the room keeps drawing cleanly.
  - Actual: room geometry draws as stacked, blurred ghost copies (07:51–07:55), then most of the room is gone and the player runs on a near-empty background (07:56–08:02) until `GRAVITY RESTORED` resets it. Same smear family as the 14:14 report, now also in `DROWNED CLOISTER`.
  - It could be an intended effect, but it hides platforms and hazards, so it needs a design call.
- **Evidence:** `2026/12/27/16:15-seraph.mp4` (07:51–08:03); frames `/workspace/vein-qa/2026-12-27-1610/seraph-vein/f_473.png` (smear), `f_478.png` (missing geometry)

### 2. Debug `deaths` counter stays at 0 after 8 deaths — Minor (still present)
- **Build / Commit / Seed:** `V11.1.0 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and die (for example, to the boss in `SUNKEN SANCTUM`).
  2. Press `R` to respawn, then read `window.__GAME_DEBUG__.getState().deaths`.
- **Expected vs. Actual:**
  - Expected: `deaths` goes up by one per death.
  - Actual: `deaths` was 0 in all 246 polls, including on `screen=dead`. `archivist.deaths` in the same state reported 10, and `bossRush.deaths` stayed 0.
- **Evidence:** `/workspace/vein-qa/2026-12-27-1610/seraph-vein/telemetry.json` (`debugGlobals.deathsSeen = [0]`, `fullEndState.archivist.deaths = 10`)
