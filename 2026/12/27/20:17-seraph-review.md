# Seraph Vein — QA Playtest Review (2026-12-27 20:17 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V11.2.1 THE QUILL OF SERAPHIM` (title text; was V11.2.0 at 18:13 — new `seraph_vein_bg.wasm` ETag `a070406f…`, HTML ETag `5caec0f6…` unchanged) | Seed: `72ZLBN58` (from `__GAME_DEBUG__`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, canvas backing 800×450, 482.7s scripted loop / 493.5s recording)
**Video:** `2026/12/27/20:17-seraph.mp4` (35.8 MB, 960×540, 493.5s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:12).

## Perf & Stability
- **FPS:** avg **53.20** | min 6.0 | p5 30.03 | median 59.88. Per-30s windows 50.9–55.8.
- **Stalls (>250ms):** 0 (max frame 167ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 247 polls.
  - Screens seen: `title`, `play`, `map`, `pause`, `dead`.
  - Rooms (4): `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SALT CRYPT` (32 room entries).
  - Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
  - Boss: `VESPER-PUPPET OF THE CHOIR` (`SUNKEN SANCTUM`). Abilities: none unlocked.

## Verified Fixes & What Worked
- **Camera zoom-out during `CONCLAVE TURF WAR` / `GRAVITY FOLDS` (Major from 18:13): verified fixed** in V11.2.1. Extracted frames in `NAVE GATE` (`f_170.png`), `DROWNED CLOISTER` (`f_160.png`), and inverted `SUNKEN SANCTUM` during `GRAVITY FOLDS` (`f_278.png`) all stay at full play-scale zoom with readable player, hazards, and HUD — no grey-void shrink.
- **Title → gameplay:** first click on `BEGIN DESCENT` started the run (`screen=play` at 00:09).
- **Map / pause:** opened and closed cleanly early (map 00:34, pause 00:39) and late (map 07:27, pause 07:31). `Escape` while map open returned to `play`.
- **Deaths / respawn:** `getState().deaths` = 8, matching `archivist.deaths` = 8 (counter fix still holds). `FALLEN` cards seen at 01:18, 02:19, 05:59 (boss projectiles, `SUNKEN SANCTUM`), 03:31, 07:08 (`DROWNED CLOISTER`), 05:04 (`NAVE GATE`). Every `R` respawn returned to `play`.
- **Room transitions** clean, including `MIRROR-ARCH · NO LOAD SCREEN` into `SALT CRYPT` (01:26). `MAX HP UP` pickup at 01:34.

## Bug Repro Packs

### 1. Adjacent `SPIKE VEIN` hazard labels overlap each other in `DROWNED CLOISTER` — Minor
- **Build / Commit / Seed:** `V11.2.1 THE QUILL OF SERAPHIM` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start a run and enter `DROWNED CLOISTER` from `NAVE GATE`.
  2. Look at the bottom-left hazard callout labels around 02:40.
- **Expected vs. Actual:**
  - Expected: each `SPIKE VEIN` callout label is spaced cleanly without overlapping neighboring text.
  - Actual: two `SPIKE VEIN` labels draw on top of each other in the bottom-left corner, garbling the text.
- **Evidence:** `2026/12/27/20:17-seraph.mp4` (02:40); frame `/workspace/vein-qa/2026-12-27-2010/seraph-vein/f_160.png`
