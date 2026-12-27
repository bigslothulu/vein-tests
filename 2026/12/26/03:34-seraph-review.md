# Seraph Vein — QA Playtest Review (2026-12-26 03:34 EST)

**Status:** FAIL — 0 Critical, 1 Major, 1 Minor (Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** None displayed on screen (live build, 2026-12-26 03:34 EST)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 31.5s real-time loop / 39.16s recording)
**Video:** `2026/12/26/03:34-seraph.mp4`

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 3.21 | min 0.68 | p5 1.05 | median 3.16 (124 frames)
- **Stalls (>250ms):** 70 / 123 deltas (56.9%), max delta 1466.5ms
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (fell back from WebGPU to WebGL: `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`)
- **Debug Global:** `window.__GAME_DEBUG__` not exposed (only `window.__seraphReady = true`)

## Visual & Gameplay Verification (`videoReview`)
- No visual glitches, z-fighting, broken shaders, HUD clipping, or post-load black frames (intentional stylistic film-grain overlay).
- Title screen, 6 pink HUD pips, `SUNKEN NAVE` room label, and `VEIN MAP` control hints are all legible at 960×540.
- Confirmed working:
  - Title-to-gameplay click: `00:02–00:03`
  - Movement (Arrows / A,D): `00:07+`
  - Dash (pink horizontal motion-blur trail): `00:07–00:08`, `00:34–00:35`
  - Jump / airborne (`Space` / `W`): `00:13–00:14`, `00:19`, `00:36–00:38`
  - Attack (white/red slash arc): `00:20`, `00:21`, `00:36`
  - `VEIN MAP` toggle (`Tab` / `M`): opens `00:22`, closes `00:27`; opens `00:28`, closes `00:29`

## Bug Repro Packs

### 1. Severe frame-rate drop under SwiftShader software WebGL — Major (Needs Design Review)
- **Build / Commit / Seed:** None displayed on screen (live build, 2026-12-26)
- **Steps to Reproduce:**
  1. Launch headless Chromium at 960×540 with `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`.
  2. Navigate to https://seraph-vein.apps.grok.bot and click canvas center `(480, 270)` to enter `SUNKEN NAVE`.
  3. Run 31.5s of timed real-time movement/jump/attack/map holds while sampling `requestAnimationFrame` deltas.
- **Expected vs. Actual:** Expected smooth playable frame rate (>20 FPS) and reliable short taps. Actual avg 3.21 FPS with 56.9% stalled frames (>250ms); short ~110ms taps can drop between frames (500ms holds were needed for reliable `Tab`/`M` toggles).
- **Evidence:** `2026/12/26/03:34-seraph.mp4`

### 2. `Escape` triggers no pause screen or overlay — Minor (Needs Design Review)
- **Build / Commit / Seed:** None displayed on screen (live build, 2026-12-26)
- **Steps to Reproduce:**
  1. Start gameplay in `SUNKEN NAVE`.
  2. Hold `Escape` for 500ms at `00:29.5`, then again at `00:31.0`.
- **Expected vs. Actual:** Expected a pause menu or indicator if pause is intended. Actual gameplay view stays unchanged with no pause overlay (`00:29–00:32`).
- **Evidence:** `2026/12/26/03:34-seraph.mp4` (`00:29–00:32`)
