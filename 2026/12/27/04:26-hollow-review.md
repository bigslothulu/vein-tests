# Hollow Vein — QA Playtest Review (2026-12-27 04:26 EST)

**Status:** FAIL — 0 Critical, 1 Major, 2 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.1 SANCTUM OF BLADE AND GLASS` (HTML Last-Modified Dec 27, 2026 04:04 EST; `cavern.js` 04:26 EST; `cavern_bg.wasm` 04:26 EST — **new build**)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 601.3s real-time loop / 612.20s recording)
**Video:** `2026/12/27/04:26-hollow.mp4` (5.8 MB, 15,305 frames, 25 fps, 960×540)

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 41.64 | min 2.86 | p5 20.04 | median 59.88
- **Stalls (>250ms):** 2 (startup only: 350ms, 333ms; **0 stalls after 60s**)
- **FPS per 30s window:** 41.73, 38.43, 39.76, 41.28, 41.33, 42.3, 41.97, 42.2, 41.52, 40.31, 41.6, 42.9, 41.58, 41.47, 41.9, 43.14, 42.99, 41.9, 41.27, 42.14, 44.56
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (SwiftShader fallback)
- **Console Info (1):** `wgpu adapter: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver) (WebGL2)`
- **Debug Global:** `window.__GAME_DEBUG__` exposed. Rooms visited (7): `MOSS SHRINE` (0), `SPORE GALLERY` (1), `ROOT CROSSING` (2), `LANTERN WELL` (3), `DASH CHASM` (4), `MOLTEN SPAN` (7, biome 1), `MOSS RELIQUARY` (18, biome 0). Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Explore steps: 178 (17 direction flips). Deaths: 8 (all respawned cleanly via `R`).

## Verified Fixes Since `3.0` (02:54 EST)
- **Map stacking on death screen (`THE VEIL CLOSES`) — FIXED:** Explicitly tested `Tab` while dead (`00:45–00:46`, `dead-tab-check.png`); state stayed `dead/modal:death` with 0 `dead && map` polls across the entire 10-minute run.
- **Top-right HUD control hint clipping at 960×540 — FIXED:** `E THREAD · Q FORM · M MAP` fits completely inside the right viewport margin during gameplay (`start.png`, `mid3.png`, `end.png`).
- **SwiftShader FPS — IMPROVED:** Avg jumped from 35.13 to **41.64 FPS** (median 30.03 → **59.88 FPS**) with 0 stalls after startup.

## Visual & Gameplay Verification (`videoReview` + Screenshot Audit)
- Clean WebGL2 rendering throughout with zero z-fighting, flickering, black frames, or soft-locks.
- `PAUSED` menu (`09:26`) defaults cleanly to `RESUME`, fits cleanly with zero clipping, and does not stack with other overlays.
- `F3` perf overlay (`00:34`) sits cleanly below the top-right HUD without overlapping room titles or controls.
- Bottom control bar fits cleanly across the bottom edge on both title and gameplay screens.
- Passing the shrine in `MOSS SHRINE` does not auto-trap the player, and `ENTER LOADOUT` appears cleanly at bottom-center. *(Note: Early `Enter` shrine test collided with a lethal enemy hit at `00:29`, so the loadout modal interior was not verified this run.)*

## Bug Repro Packs

### 1. Bitmap font renders punctuation glyphs `'`, `(`, `)` as literal `X` — Major
- **Build / Commit / Seed:** `3.1 SANCTUM OF BLADE AND GLASS`
- **Steps to Reproduce:**
  1. Start gameplay at `https://hollow-vein.apps.grok.bot`.
  2. Press `F3` to open the performance overlay and inspect the GPU adapter line.
  3. Press `Tab`/`M` to open the map overlay and inspect the title header.
- **Expected vs. Actual:** Expected apostrophe and parentheses to render properly (`CARTOGRAPHER'S PARCHMENT`, `ANGLE (GOOGLE) VULKAN 1.3.0 (SWIFTSHADER ...`). Actual: Missing glyphs fall back to literal `X`, displaying `CARTOGRAPHERXS PARCHMENT` (`09:32`) and `ANGLE XGOOGLEX VULKAN 1.3.0 XSWIFTSHADER ...` (`00:34`).
- **Evidence:** `2026/12/27/04:26-hollow.mp4` (`00:34`, `09:32`), `/workspace/vein-qa/2026-12-27-0416/hollow-vein/mid3.png`, `mid4.png`

### 2. `CARTOGRAPHER'S PARCHMENT` modal overlaps the top-right HUD control hint — Minor
- **Build / Commit / Seed:** `3.1 SANCTUM OF BLADE AND GLASS`
- **Steps to Reproduce:**
  1. Enter gameplay at `960×540`.
  2. Press `Tab`/`M` to open `CARTOGRAPHER'S PARCHMENT`.
- **Expected vs. Actual:** Expected the map modal and top-right HUD hint to remain clear of each other (or for the HUD hint to dim/hide behind the modal). Actual: The top-right corner of the parchment border overlaps and hides the `E` in `E THREAD · Q FORM · M MAP` (`09:32`).
- **Evidence:** `2026/12/27/04:26-hollow.mp4` (`09:32`), `/workspace/vein-qa/2026-12-27-0416/hollow-vein/mid4.png`

### 3. Detached/unconnected room node shown on `CARTOGRAPHER'S PARCHMENT` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `3.1 SANCTUM OF BLADE AND GLASS`
- **Steps to Reproduce:**
  1. Explore from `MOSS SHRINE` through `SPORE GALLERY`, `ROOT CROSSING`, `LANTERN WELL`, `MOLTEN SPAN`, and `MOSS RELIQUARY`.
  2. Open the map with `Tab`/`M` (`INK 31 PCT`).
- **Expected vs. Actual:** Expected adjacent/visited rooms to show connecting corridors (unless representing an intentional secret/disconnected biome warp). Actual: One visited square appears floating to the right of the main connected cluster with no corridor line (`09:32`).
- **Evidence:** `2026/12/27/04:26-hollow.mp4` (`09:32`), `/workspace/vein-qa/2026-12-27-0416/hollow-vein/mid4.png`
