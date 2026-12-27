# Hollow Vein — QA Playtest Review (2026-12-27 00:51 EST)

**Status:** FAIL — 0 Critical, 1 Major, 3 Minor (Needs Design Review)
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `2.9 BLADE AND BELL` (Last-Modified Dec 26, 2026 11:56 PM EST)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 308.8s real-time loop / 321.08s recording)
**Video:** `2026/12/27/00:51-hollow.mp4`

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 4.42 | min 1.03 | p5 1.94 | median 4.29 (1,417 frames)
- **Stalls (>250ms):** 492 / 1,416 deltas (34.7%), max delta 966.7ms
- **FPS per 30s window:** 4.30, 3.85, 5.34, 5.18, 4.21, 5.14, 4.21, 4.22, 3.62, 4.44, 4.04
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (fell back to WebGL2 ANGLE SwiftShader)
- **Debug Global:** `window.__GAME_DEBUG__` exposed (20 members; `getState()` polled every 2s, 176 polls). Note: `SHRINE LOADOUT` is not reflected in `getState()` (`mode` stayed `"play"` while open).

## Visual & Gameplay Verification (`videoReview`)
- Clean WebGL2 render: no crashes, post-load black frames, missing shaders, or z-fighting; camera keeps action centered.
- **Coverage note:** Moving right in `MOSS SHRINE` (`x: 272 -> 445`) opened `SHRINE LOADOUT` (`ENTER LEAVE`) at `00:11`. Because the automated script did not press `Enter` again to dismiss it, movement/form-switching/other rooms were blocked for the remainder of the run (test-script gap, not a confirmed soft-lock—panel clearly advertises `ENTER LEAVE`).

## Bug Repro Packs

### 1. Low frame rate under SwiftShader software WebGL — Major (Needs Design Review)
- **Build / Commit / Seed:** `2.9 BLADE AND BELL`
- **Steps to Reproduce:**
  1. Launch headless Chromium at 960×540 with `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`.
  2. Open https://hollow-vein.apps.grok.bot, press `Enter` on `DESCEND`, and run 309s play loop sampling `requestAnimationFrame` deltas.
- **Expected vs. Actual:** Expected playable FPS (>20 FPS). Actual avg 4.42 FPS, 34.7% stalled frames (>250ms), max delta 966.7ms.
- **Evidence:** `2026/12/27/00:51-hollow.mp4`

### 2. Bottom WebGL2 status line overlaps control hints at 960×540 — Minor (Needs Design Review)
- **Build / Commit / Seed:** `2.9 BLADE AND BELL`
- **Steps to Reproduce:**
  1. Load the game at 960×540.
  2. Inspect the bottom HUD on the title screen and during gameplay.
- **Expected vs. Actual:** Expected status text and control hints to stay separated. Actual: Both wrap to 2 lines and collide in the lower-middle (e.g., `"driver)"` renders directly over `"Form"`), permanently visible on both title and gameplay screens.
- **Evidence:** `2026/12/27/00:51-hollow.mp4`

### 3. Map (`CARTOGRAPHER'S PARCHMENT`) opens behind `SHRINE LOADOUT` so both modals stack — Minor (Needs Design Review)
- **Build / Commit / Seed:** `2.9 BLADE AND BELL`
- **Steps to Reproduce:**
  1. Enter `MOSS SHRINE` and move right until `SHRINE LOADOUT` opens (`00:11`).
  2. Press `Tab` or `M`.
- **Expected vs. Actual:** Expected only one modal panel open at a time (or map replaces/blocks behind loadout). Actual: Map opens while `SHRINE LOADOUT` stays drawn over the center of the parchment (`00:43–00:46`, `00:56–00:57`, `02:49–02:52`, `03:06–04:10`, `04:30–04:54`, `05:12–05:20`).
- **Evidence:** `2026/12/27/00:51-hollow.mp4`

### 4. `F3` perf overlay covers top-left `"MOSS SHRINE"` label — Minor (Needs Design Review)
- **Build / Commit / Seed:** `2.9 BLADE AND BELL`
- **Steps to Reproduce:**
  1. In `MOSS SHRINE` at 960×540, toggle `F3`.
- **Expected vs. Actual:** Expected perf overlay to sit clear of room HUD text. Actual: White perf text renders directly over `"MOSS SHRINE"` (`01:04`, `03:10–03:11`, `05:16–05:17`). Also note: on load (`00:06–00:10`), `"MOSS SHRINE"` renders simultaneously in both top-left and top-middle.
- **Evidence:** `2026/12/27/00:51-hollow.mp4`
