# Seraph Vein — QA Playtest Review (2026-12-27 06:44 EST, supplemental rerun)

**Status:** FAIL — 0 Critical, 0 Major, 1 Minor (Needs Design Review). Gameplay coverage restored: ~7.1 minutes of real gameplay (the 06:19 EST run was stuck on the title menu).
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V7.0 SOVEREIGN LITURGY` | Seed `72ZLBN58` (HTML Last-Modified Dec 27, 2026 05:06 EST — same build as the 06:19 EST run)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 425.8s scripted loop / 438.6s recording). Started by mouse-clicking `BEGIN DESCENT` at (410, 204), then moved the cursor to (950, 530), away from the menus.
**Video:** `2026/12/27/06:44-seraph.mp4` (45.5 MB, 10,964 frames, 25 fps, 960×540, 438.56s)
**Why rerun:** The 06:19 EST run spent its whole 10 minutes on the title menu because mouse hover locked the menu highlight, so it got under 5 minutes of gameplay.

## Perf & Stability
- **FPS (gameplay):** avg 35.01 | min 3.75 | p5 15.02 | median 59.88
- **Stalls (>250ms):** 2 (both ~267ms, around 00:37, during the early map/pause checks)
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console:** warning `No available adapters.` (SwiftShader fallback); info `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 218 polls. Screens seen: `title`, `play`, `map`, `pause`, `dead`.

## Visual & Gameplay Verification (extracted frames + screenshots)
- **Start:** `BEGIN DESCENT` was highlighted on the title screen (`title.png`, 00:08). Clicking it started gameplay in `NAVE GATE` at 00:11, with `screen=play` confirmed by debug state well within the first 30 seconds (`start.png`).
- **Rooms:** `NAVE GATE` → `DROWNED CLOISTER` (00:59) → `SINGING WELL` (01:15) → `DROWNED CLOISTER` (01:41) → `NAVE GATE` (01:53). From about 02:26 the player was in the `NAVE GATE` area labeled `SANCTUM ASTROLABE · GRAVITY FOLDS`, where the player sprite is drawn upside down (frames at 02:26–02:28).
- **Movement / jumps / dashes / attacks:** Left/right movement, jumps, double-jump inputs, `Shift` dashes, and `J`/`Z` attacks all ran (128 explore steps, 11 direction reversals). The player position changed in response to input.
- **Stances:** `Q` cycled all three stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS` (17 stance inputs).
- **Death / respawn:** Died in `SINGING WELL` at about 01:35 (HP 0). The `FALLEN — PRESS JUMP TO RISE` screen showed, and a `Space` jump input respawned the player at full HP (6) by 01:37. Respawn works.
- **Map:** `Tab` opened `VEIN MAP` (00:37) and `M` opened it again (06:45). `Escape` closed the map and returned to `play` without opening pause.
- **Pause:** `Escape` opened `PAUSED` (00:41 and 06:48). `Tab` while paused did nothing (stayed paused). `Escape` resumed. All overlay checks ended in `play`.
- **Verified fix:** The pause menu now defaults to `RESUME` highlighted (00:42, 06:48). This was `CHOIR OF TRIALS` in the V6.0 runs.
- **Verified fix:** The map and pause overlays are uniformly dim. No bright light cones bleed through, and there are no cyan strips on the map edges (00:37, 00:42, 06:45, 06:48).
- **Verified fix:** The title footer `UP DOWN ENTER CLICK` sits on its own row below `CONTROLS AND ABILITIES` with no overlap (`title.png`).
- **Not retested:** The 06:19 EST Major bug (title-menu keyboard navigation locked by mouse hover) was deliberately bypassed by clicking `BEGIN DESCENT`. It should be treated as still open until a keyboard-start test passes.

## Bug Repro Packs

### 1. Player sprite frequently clipped by or outside the viewport edges in the gravity-folds area — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V7.0 SOVEREIGN LITURGY` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Load `https://seraph-vein.apps.grok.bot` at `960×540` and click `BEGIN DESCENT`.
  2. Move through `DROWNED CLOISTER` and `SINGING WELL`, then return to `NAVE GATE`.
  3. At about 02:26, enter the upper `NAVE GATE` area labeled `SANCTUM ASTROLABE · GRAVITY FOLDS` (the player is drawn upside down).
  4. Keep moving left and right, and watch where the player sprite is drawn.
- **Expected vs. Actual:** Expected the camera to keep the player fully visible. Actual: from about 02:29 to the end (07:17), the player is often cut off at the bottom-left, bottom-right, or top edge, and in several frames it is not visible at all (`midX.png` at about 03:1x, 04:10, 05:30, 06:46, `end.png` at 07:17). Debug state shows the player alive and moving (x sweeps between 11 and 2869, y mostly 17–100). It may be intended camera framing for the inverted gravity-fold section, so this is flagged for design review.
- **Evidence:** `2026/12/27/06:44-seraph.mp4` (02:50, 03:10, 04:10, 05:30, 06:46, 07:17), `/workspace/vein-qa/2026-12-27-seraph-rerun/seraph-vein/midX.png`, `/workspace/vein-qa/2026-12-27-seraph-rerun/seraph-vein/end.png`, `/workspace/vein-qa/2026-12-27-seraph-rerun/seraph-vein/frames/m250.png`, `frames/m437.png`, `frames/f406.png`

## Notes
- Supplemental rerun of the 06:19 EST Seraph Vein playtest. Recording started at 06:44 EST. Gameplay ran for about 7.1 minutes (00:11–07:17).
- No source files or earlier recordings were modified.
