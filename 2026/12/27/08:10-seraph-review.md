# Seraph Vein — QA Playtest Review (2026-12-27 08:10 EST)

**Status:** FAIL — 0 Critical, 1 Major, 1 Minor (2 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V8.0 MIRROR-CLEFT APOCALYPSE` (**new build**; HTML Last-Modified Dec 27, 2026 07:30 EST, ETag `c05bbd53…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 545.1s scripted loop / 556.1s recording). Started by clicking `BEGIN DESCENT` at (410, 204), then moving the cursor to (950, 530).
**Video:** `2026/12/27/08:10-seraph.mp4` (35.0 MB, 13,902 frames, 25 fps, 960×540, 556.08s)

## Perf & Stability
- **FPS:** avg **34.80** | min 4.0 | p5 15.02 | median 59.52
- **Stalls (>250ms):** 0 (max frame delta 250ms)
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console:** warning `No available adapters.` (SwiftShader fallback); info `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 277 polls. Screens: `title`, `play`, `map`, `pause`, `dead`. Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`. 166 explore steps, 20 direction reversals. Abilities: none unlocked. Bosses: none encountered.

## Visual & Gameplay Verification (`videoReview` + debug state + screenshots)
- **Start:** Title shows `V8.0 MIRROR-CLEFT APOCALYPSE` with `BEGIN DESCENT` highlighted (`title.png`, 00:06). Click started gameplay in `NAVE GATE` at 00:09 (`screen=play`, confirmed by debug state within 10s).
- **Rooms:** `NAVE GATE` → `DROWNED CLOISTER` (00:55) → `SINGING WELL` (01:09) → `DROWNED CLOISTER` (01:37) → death (01:47) → respawn `NAVE GATE` (01:49). Floating lore text renders cleanly (`FLOOD SEAL BROKEN…` 00:48, `TWO SERAPHS SHARE THIS CHAMBER` 04:11).
- **Death / respawn:** HP fell 6→0 by 01:47; `FALLEN` screen shown, `R` respawned at full HP (6) in `NAVE GATE` at 01:49.
- **Map / pause:** `Tab` opened `VEIN MAP` (00:35, 08:31); `Escape` closed it straight to `play`. `Escape` opened `PAUSED` with `RESUME` highlighted (00:39, 08:35); `Escape` resumed. Overlays legible and uniformly dimmed. All 4 overlay checks ended in `play`.
- **Stances:** `Q` cycled all three stances repeatedly; HUD label updates (`CHOIR HALBERD` / `VESPER BLADE` + `BLOOD-ECLIPSE` tag, `midX.png`, `end.png`).
- **Red full-screen flashes** at 00:58 and 01:26 during room transitions — look intentional (style), noted only.
- **Not retested:** the 06:19 EST title-menu keyboard/mouse-hover lock was bypassed with a mouse click on `BEGIN DESCENT`; treat as still open until a keyboard-start test passes.

## Bug Repro Packs

### 1. Player confined to the upper `NAVE GATE` gravity-fold corridor for the rest of the run (~7 minutes) — Major (Needs Design Review)
- **Build / Commit / Seed:** `V8.0 MIRROR-CLEFT APOCALYPSE` | Seed not shown
- **Steps to Reproduce:**
  1. Load `https://seraph-vein.apps.grok.bot` at `960×540`, click `BEGIN DESCENT`.
  2. Die once (e.g. in `DROWNED CLOISTER`) and respawn in `NAVE GATE` with `R`.
  3. Move left along `NAVE GATE` with jumps/dashes until the player enters the inverted `SANCTUM ASTROLABE · GRAVITY FOLDS` area (~02:10).
  4. Keep exploring left/right with jumps, double jumps, dashes and attacks.
- **Expected vs. Actual:** Expected a reachable way back down or onward into other rooms. Actual: from 02:29 to the end (09:15) the player never left this area — debug `y` stayed 17–174 while `x` swept the full 11–2869 width of the room, with no room change across ~130 explore steps. It may be an unmapped exit or intended puzzle design, but it is a potential progression soft-lock for the scripted run, so it needs a design call.
- **Evidence:** `2026/12/27/08:10-seraph.mp4` (02:10–09:15), `/workspace/vein-qa/2026-12-27-0810/seraph-vein/midX.png` (04:10), `end.png` (09:15), `telemetry.json` polls.

### 2. Player sprite overlaps the platform in the gravity-fold area — Minor (Needs Design Review; related to 06:44 EST camera clipping)
- **Build / Commit / Seed:** `V8.0 MIRROR-CLEFT APOCALYPSE` | Seed not shown
- **Steps to Reproduce:**
  1. Follow steps 1–3 above.
  2. Move and dash along the corridor and watch the player sprite.
- **Expected vs. Actual:** Expected the player sprite to align with the surface it stands on. Actual: the player is visible in frames at 03:14, 04:10, 07:13 and 08:55, so camera framing is improved, but the lower part of the sprite overlaps the gray platform. Whether this overlap is intended for inverted gravity needs a design check.
- **Evidence:** `2026/12/27/08:10-seraph.mp4` (03:14, 04:10, 07:13, 08:55), `/workspace/vein-qa/2026-12-27-0810/seraph-vein/overlap-0314.png`, `/workspace/vein-qa/2026-12-27-0810/seraph-vein/midX.png`

## Notes
- Recording started 08:10 EST; ~9.1 minutes of real gameplay (00:09–09:15).
- No source files were modified.
