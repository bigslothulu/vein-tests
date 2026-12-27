# Seraph Vein — QA Playtest Review (2026-12-27 02:31 EST)

**Status:** FAIL — 0 Critical, 0 Major, 2 Minor (Needs Design Review)
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `v6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58` (Document Last-Modified Dec 27, 2026 01:42 EST; `seraph_vein.js` 02:29 EST; `seraph_vein_bg.wasm` 02:30 EST)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 602.2s real-time loop / 613.76s recording)
**Video:** `2026/12/27/02:31-seraph.mp4`

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 24.4 | min 2.4 | p5 10.0 | median 30.03
- **Stalls (>250ms):** 59 (0.4% of frames), max delta 416.7ms
- **FPS per 30s window:** 24.5, 19.8, 24.8, 24.3, 25.8, 26.6, 26.0, 23.2, 25.5, 23.5, 21.3, 21.3, 25.7, 26.8, 26.2, 24.4, 24.8, 24.2, 25.0, 24.0, 25.3
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (WebGL SwiftShader fallback: `GPU ready backend=Gl...`)
- **Debug Global:** `window.__GAME_DEBUG__` exposed (307 polls). Rooms visited in `SUNKEN NAVE`: `NAVE GATE` (0), `DROWNED CLOISTER` (1), `SINGING WELL` (3). Stances cycled: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.

## Verified Fixes Since Previous Run (00:45)
- **SwiftShader FPS:** Jumped from 1.85 FPS (60.4% stalls) to **24.4 FPS** (median 30.03, 0.4% stalls).
- **Foreground world geometry over `VEIN MAP`:** Fixed (`00:35`, `09:26`—no shrine pedestal or vertical glass pillars render over the map).
- **`PAUSED` stacking over `VEIN MAP`:** Fixed (`00:38`, `09:30`—`PAUSED` cleanly replaces `VEIN MAP` with no HUD/header overlap).

## Visual & Gameplay Verification (`videoReview`)
- Smooth, readable movement, jumps, dashes, attacks, floating-orb enemy encounters, red damage flashes, and stance switching (`CHOIR HALBERD` at `00:59`, `PRISM TWIN-FANGS` at `01:17`).
- 4 `"FALLEN"` deaths (`01:35`, `04:34`, `08:18`, `08:56`) transitioned cleanly and respawned without hitching or soft-locks.
- No broken shaders, z-fighting, or post-load black frames.
- Note on title screen (`00:01–00:05`): minor visual polish note—bottom three menu items have tighter vertical spacing than top items.

## Bug Repro Packs

### 1. Pause menu defaults highlight to `CHOIR OF TRIALS` instead of `RESUME` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `v6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start gameplay in `SUNKEN NAVE`.
  2. Press `Escape` to open the `PAUSED` menu (either directly or from `VEIN MAP`).
- **Expected vs. Actual:** Expected `RESUME` to be highlighted by default so pressing `Enter` returns to gameplay. Actual: `CHOIR OF TRIALS` is highlighted by default (`00:38`, `09:30`).
- **Evidence:** `2026/12/27/02:31-seraph.mp4` (`00:38`, `09:30`), `/workspace/vein-qa/2026-12-27-0228/seraph-vein/mid2.png`, `mid3.png`

### 2. Bright cone-shaped light bleeds through the dark overlay on `VEIN MAP` and `PAUSED` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `v6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Enter `SUNKEN NAVE` and open `VEIN MAP` (`Tab`/`M`) or `PAUSED` (`Escape`).
  2. Inspect the bottom-left and bottom-center of the dark backdrop overlay.
- **Expected vs. Actual:** Expected uniform dimming behind full-screen modal overlays (unless intentional atmospheric bleed). Actual: Distinct bright cone-shaped light bleeds cut through the dark overlay at bottom-left and bottom-center on both `VEIN MAP` (`00:35`, `09:26`) and `PAUSED` (`00:38`, `09:30`).
- **Evidence:** `2026/12/27/02:31-seraph.mp4` (`00:35`, `00:38`, `09:26`, `09:30`), `/workspace/vein-qa/2026-12-27-0228/seraph-vein/mid2.png`, `mid3.png`
