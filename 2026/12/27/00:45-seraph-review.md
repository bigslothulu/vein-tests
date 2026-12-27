# Seraph Vein — QA Playtest Review (2026-12-27 00:45 EST)

**Status:** FAIL — 0 Critical, 1 Major, 2 Minor (1 UI bug, 1 Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** Live build (Last-Modified Dec 26, 2026 11:15 PM EST; no version text shown)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 314.9s real-time loop / 328.84s recording)
**Video:** `2026/12/27/00:45-seraph.mp4`

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 1.85 | min 0.40 | p5 0.61 | median 2.31 (607 frames)
- **Stalls (>250ms):** 366 / 606 deltas (60.4%), max delta 2516.6ms
- **FPS per 30s window:** 3.31, 2.19, 1.71, 1.85, 1.49, 1.22, 1.71, 1.77, 1.84, 1.48, 1.92
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (fell back to WebGL: `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`)
- **Debug Global:** `window.__GAME_DEBUG__` exposed (30 members; `getState()` polled every 2s, 179 polls).

## Visual & Gameplay Verification (`videoReview`)
- Title menu (`BEGIN DESCENT / CHOIR OF TRIALS / GLASS SERAPH OFF / ECLIPSE APOCRYPHA LOCKED / CONTROLS AND ABILITIES`) starts via `Enter` (center canvas click no longer starts it).
- Confirmed working in `NAVE GATE (SUNKEN NAVE)`: movement (`x: 11 -> 314`), jumps, `Q` weapon stance cycling (`VESPER BLADE -> CHOIR HALBERD -> PRISM TWIN-FANGS -> VESPER BLADE`, HUD updates immediately), `Tab`/`M` map toggle, and `Escape` pause/resume.
- Stylistic pixel art, lighting, and camera framing remain clean and legible at 960×540 during active play.
- **Coverage note:** Map/pause remained open for ~220s of the 315s loop (due to rapid-toggle sequences + dropped presses at ~1.85 FPS), so rooms beyond `NAVE GATE`, enemies, and bosses were not reached.

## Bug Repro Packs

### 1. Severe frame-rate drop under SwiftShader software WebGL — Major (Needs Design Review)
- **Build / Commit / Seed:** Live build (Last-Modified Dec 26, 2026 11:15 PM EST; no version text shown)
- **Steps to Reproduce:**
  1. Launch headless Chromium at 960×540 with `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`.
  2. Open https://seraph-vein.apps.grok.bot and press `Enter` on `BEGIN DESCENT`.
  3. Run ~315s play loop sampling `requestAnimationFrame` deltas.
- **Expected vs. Actual:** Expected playable FPS (>20 FPS) with reliable short taps. Actual avg 1.85 FPS (median frame time 433ms, 60.4% frames >250ms, max delta 2516.6ms); 380–500ms key taps can fall between frames.
- **Evidence:** `2026/12/27/00:45-seraph.mp4`

### 2. Foreground world elements render on top of `VEIN MAP` and break `PAUSED` background dimming — Minor
- **Build / Commit / Seed:** Live build (Last-Modified Dec 26, 2026 11:15 PM EST)
- **Steps to Reproduce:**
  1. Enter `NAVE GATE (SUNKEN NAVE)`.
  2. Open `VEIN MAP` (`Tab`/`M`) or open `PAUSED` (`Escape`).
- **Expected vs. Actual:** Expected full-screen UI overlays (`VEIN MAP` and `PAUSED` dim layer) to render strictly above all world geometry. Actual: Foreground elements (glowing blue shrine pedestal and vertical glass pillars) render on top of `VEIN MAP` whenever open (`00:46–00:53`, `01:04–02:07`), and escape the pause dim overlay, leaving a bright un-dimmed rectangular block at bottom-center during pause (`04:26–05:13`, `05:16–05:20`).
- **Evidence:** `2026/12/27/00:45-seraph.mp4`

### 3. `PAUSED` menu stacks over `VEIN MAP` and HUD text overlaps map header — Minor (Needs Design Review)
- **Build / Commit / Seed:** Live build (Last-Modified Dec 26, 2026 11:15 PM EST)
- **Steps to Reproduce:**
  1. Open `VEIN MAP` (`Tab`/`M`), then press `Escape` (or press `Tab` while paused).
- **Expected vs. Actual:** Expected map to close when pausing (or pause to replace map) with no overlapping text. Actual: `PAUSED` menu draws on top of `VEIN MAP`, `"SUNKEN NAVE"` overlaps `"VEIN MAP"`, and equipped stance (`"VESPER BLADE"` / `"PRISM TWIN-FANGS"`) overlaps `"COMPLETION 1%"` (`01:02–01:03`, `02:12–03:03`, `03:09–03:12`).
- **Evidence:** `2026/12/27/00:45-seraph.mp4`
