# Hollow Vein — QA Playtest Review (2026-12-27 02:54 EST)

**Status:** FAIL — 0 Critical, 1 Major, 1 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.0 CATHEDRAL OF LIVING STONE` (Document Last-Modified Dec 27, 2026 02:09 EST; `cavern.js` 02:29 EST; `cavern_bg.wasm` 02:30 EST)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 600.9s real-time loop / 612.76s recording)
**Video:** `2026/12/27/02:54-hollow.mp4`

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 35.13 | min 3.0 | p5 20.0 | median 30.03
- **Stalls (>250ms):** 2 (startup only: 333ms and 283ms)
- **FPS per 30s window:** 35.3, 32.6, 36.5, 36.3, 35.0, 34.2, 36.3, 34.2, 35.1, 36.0, 35.2, 37.1, 34.8, 36.1, 35.4, 35.0, 35.6, 36.2, 33.7, 31.6, 35.9
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (WebGL2 SwiftShader fallback)
- **Debug Global:** `window.__GAME_DEBUG__` exposed. Rooms visited: `MOSS SHRINE` (0), `SPORE GALLERY` (1), `LANTERN WELL` (3), `ROOT CROSSING` (2). Forms seen: `VEIN NEEDLE`, `CENSER GREATBLADE`. Parries: 1 (`05:19`). Deaths: 11 (respawned cleanly via `R`).

## Verified Fixes Since Previous Run (2.9)
- **SwiftShader FPS:** Jumped from 4.42 FPS to **35.13 FPS** (only 2 startup stalls >250ms).
- **Bottom WebGL2 status bar overlap:** Fixed (`00:02+`; single clean control-hint line on title and gameplay).
- **`F3` perf overlay overlap:** Fixed (`00:32`; renders cleanly in middle-right clear of `"MOSS SHRINE"` and top-right HUD).
- **Shrine auto-trap:** `"ENTER LOADOUT"` prompt now appears at bottom-center (`00:30`, `02:06`, `09:37`) without locking the player into the loadout modal on walk-by.

## Visual & Gameplay Verification (`videoReview`)
- Clean WebGL2 render throughout: no z-fighting, broken shaders, or post-load black frames.
- Smooth movement, jumps, white attack slash arcs, form switching (`Q`), parry UI (`"PARRY X1"` at `05:19`), room title banners (`"SPORE GALLERY"` at `00:52`), pause menu (`09:28`), and `R` respawn flow.
- Note: The 11 deaths were caused by the automated playtester standing still or walking into enemies/projectiles (`00:18–00:28`, etc.), not a confirmed combat bug.

## Bug Repro Packs

### 1. Map (`CARTOGRAPHER'S PARCHMENT`) stacks with `"THE VEIL CLOSES"` death screen — Major
- **Build / Commit / Seed:** `3.0 CATHEDRAL OF LIVING STONE` (Dec 27, 2026 02:09 EST)
- **Steps to Reproduce:**
  1. Enter gameplay and die (or open the map with `Tab`/`M` while dying) so `"THE VEIL CLOSES / R TO RISE AGAIN"` is displayed.
  2. Press `Tab` (or have `CARTOGRAPHER'S PARCHMENT` open as death triggers).
- **Expected vs. Actual:** Expected death screen to close/block the map cleanly so only one overlay is active. Actual: State becomes `dead/map/modal:map` and `"THE VEIL CLOSES"` renders stacked directly on top of `CARTOGRAPHER'S PARCHMENT` (`09:31–09:32`).
- **Evidence:** `2026/12/27/02:54-hollow.mp4` (`09:31–09:32`), `/workspace/vein-qa/2026-12-27-0228/hollow-vein/mid4.png`

### 2. Top-right HUD control hint text clips off the right viewport edge at 960×540 — Minor
- **Build / Commit / Seed:** `3.0 CATHEDRAL OF LIVING STONE` (Dec 27, 2026 02:09 EST)
- **Steps to Reproduce:**
  1. Launch Hollow Vein at 960×540 and enter `MOSS SHRINE`.
  2. Inspect the top-right HUD text below the active form name.
- **Expected vs. Actual:** Expected the full control hint string to fit inside the right viewport margin. Actual: The text renders as `"E THREAD Q FORM M M"` with the rest of the label cut off at the right edge (`00:07` through end of run).
- **Evidence:** `2026/12/27/02:54-hollow.mp4` (`00:07+`), `/workspace/vein-qa/2026-12-27-0228/hollow-vein/start.png`
