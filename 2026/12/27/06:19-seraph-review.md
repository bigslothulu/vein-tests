# Seraph Vein — QA Playtest Review (2026-12-27 06:19 EST)

**Status:** FAIL — 0 Critical, 1 Major, 1 Minor (10-minute gameplay loop BLOCKED at title menu)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V7.0 SOVEREIGN LITURGY` | Seed `72ZLBN58` (HTML Last-Modified Dec 27, 2026 05:06 EST — **new build** since 04:16 EST run's `V6.0`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 602.4s scripted loop / 620.7s recording) + 25s follow-up input probe
**Video:** `2026/12/27/06:19-seraph.mp4` (14.0 MB, 15,518 frames, 25 fps, 960×540)

## Perf & Stability
- **FPS (title screen only — gameplay never started in main run):** avg 21.59 | min 3.0 | p5 8.58 | median 20.04
- **Stalls (>250ms):** 1 (startup, 333ms); 0 after 3s
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console:** warning `No available adapters.` (SwiftShader fallback); info `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`
- **Debug Global:** `window.__GAME_DEBUG__` exposed; `getState().screen` stayed `title` for all 307 polls; `menuIndex` stayed `0` throughout.

## Visual & Gameplay Verification (`videoReview` + screenshots)
- Main run never left the title menu (`00:07`–`10:20`). Highlight jumped from `BEGIN DESCENT` to `GLASS SERAPH` at `00:07` (when the harness clicked canvas center to focus, which lands on that row) and never moved again; every later `Enter` toggled `GLASS SERAPH ON/OFF`.
- Follow-up probe (`probe.mp4`): 8× `ArrowUp` / 3× `ArrowDown` did not move the highlight off `GLASS SERAPH`, `Enter` did not start a run, but a **mouse click on `BEGIN DESCENT` started gameplay** (`00:15`) in `NAVE GATE`; movement, jump, attack, and damage (HP 6→5) work and render cleanly with zero errors.
- **Verified fix:** title footer hint `UP DOWN ENTER CLICK` now sits on its own row below `CONTROLS AND ABILITIES` with no overlap (previous Major).
- Not verifiable this run (blocked): pause-menu default, map overlay light bleed, stances, room transitions, combat/bosses.

## Bug Repro Packs

### 1. Title menu keyboard navigation dead once the mouse cursor rests over a menu row — Major
- **Build / Commit / Seed:** `V7.0 SOVEREIGN LITURGY` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Load `https://seraph-vein.apps.grok.bot` at `960×540`.
  2. Click the canvas center (480, 270) to focus — the cursor now rests over `GLASS SERAPH`.
  3. Press `ArrowUp` several times, then `Enter`.
- **Expected vs. Actual:** Expected arrow keys to move the highlight to `BEGIN DESCENT` and `Enter` to start the descent (the footer advertises `UP DOWN ENTER CLICK`). Actual: the highlight stays locked to the hovered row (`GLASS SERAPH`); arrows do nothing and `Enter` just toggles `GLASS SERAPH ON/OFF`. Keyboard-only players with an idle cursor over the menu cannot start the game; only a mouse click on `BEGIN DESCENT` works. Regression vs. `V6.0` (same harness started gameplay at 04:16 EST).
- **Evidence:** `2026/12/27/06:19-seraph.mp4` (`00:07`, toggling through `10:20`), `/workspace/vein-qa/2026-12-27-0619/seraph-vein/title.png` (ON), `mid2.png` / `end.png` (OFF), `/workspace/vein-qa/2026-12-27-0619/seraph-probe/probe.mp4` (`00:05`–`00:15`), `p1-after-up.png`

### 2. `__GAME_DEBUG__.getState().menuIndex` stays `0` while the visible highlight is on row 5 — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V7.0 SOVEREIGN LITURGY` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Repeat steps 1–2 above.
  2. Call `window.__GAME_DEBUG__.getState().menuIndex`.
- **Expected vs. Actual:** Expected `menuIndex` to match the highlighted item (`GLASS SERAPH` = 4). Actual: returns `0` (all 307 polls) while `GLASS SERAPH` is highlighted — suggests hover selection and keyboard selection are tracked separately (likely related to Bug 1).
- **Evidence:** `/workspace/vein-qa/2026-12-27-0619/seraph-vein/telemetry.json`, `seraph-probe` log (`menuIndex: 0` before and after arrow presses)

## Notes
- Main loop ran its full 10 minutes (no rerun: >5-minute rule), but gameplay coverage was blocked by Bug 1; next run's harness will click `BEGIN DESCENT` to start.
