# Hollow Vein — QA Playtest Review (2026-12-27 06:29 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor (Needs Design Review)
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.2 THE RESONANT CHOIR` (HTML Last-Modified Dec 27, 2026 05:31 EST — **new build** since 04:26 EST run's `3.1`)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 600.0s scripted loop / 612.3s recording)
**Video:** `2026/12/27/06:29-hollow.mp4` (6.3 MB, 15,307 frames, 25 fps, 960×540)

## Perf & Stability
- **FPS:** avg **56.35** | min 2.31 | p5 30.03 | median 59.88 (up from 41.64 avg at 04:26 EST)
- **Stalls (>250ms):** 2 (startup only; max 433ms)
- **FPS per 30s window:** 56.26, 52.0, 56.84, 56.3, 56.94, 58.74, 57.37, 55.84, 55.87, 57.14, 55.87, 56.34, 56.87, 56.4, 55.9, 58.37, 58.17, 55.44, 55.44, 56.4, 52.33
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console:** warning `No available adapters.` (SwiftShader fallback); info `wgpu adapter: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver) (WebGL2)`
- **Debug Global:** `window.__GAME_DEBUG__` exposed. Screens: `title`, `play`, `dead`, `pause`. Rooms (6): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `LANTERN WELL`, `CHAIN FOUNDRY`, `MOLTEN SPAN` (33 transitions). Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Explore steps: 173 (14 direction flips). Deaths: 15, all respawned cleanly via `R`.

## Verified Fixes Since `3.1`
- **Map title glyphs:** `CARTOGRAPHER'S PARCHMENT` apostrophe now renders (no literal `X`) (`09:30`, `mid4.png`).
- **Map vs. top-right HUD overlap:** the `E THREAD · Q FORM · M MAP` hint is hidden while the parchment is open; no overlap (`09:30`).
- **Detached map node:** the right-hand room pair now connects to the main cluster with a curved corridor line (`09:30`).
- **SwiftShader FPS:** avg 41.64 → 56.35.

## Visual & Gameplay Verification (`videoReview` + screenshots)
- Clean WebGL2 rendering; no flicker, black frames, z-fighting, or soft-locks.
- `PAUSED` (`09:27`) defaults to `RESUME` and fits cleanly; no overlay stacking. Death screen `THE VEIL CLOSES / R TO RISE AGAIN` never stacks with the map (`Tab` while dead tested).
- `F3` perf overlay (`00:33`) renders cleanly below the HUD.
- Polish note: the pixel font draws `S` with a vertical bar resembling `$` (`MOSS SHRINE`, `THE VEIL CLOSES`) — stylistic, flagged for awareness only.

## Bug Repro Packs

### 1. Frequent deaths in/near the `MOSS SHRINE` respawn area — Minor (Needs Design Review)
- **Build / Commit / Seed:** `3.2 THE RESONANT CHOIR`
- **Steps to Reproduce:**
  1. Start a run and explore left/right from `MOSS SHRINE` with jumps, slashes and dashes.
  2. Die and press `R` to rise again; continue moving around the shrine.
- **Expected vs. Actual:** Expected the respawn room to give a little breathing room after `R`. Actual: 15 deaths in 10 minutes, most in `MOSS SHRINE` shortly after respawn (e.g. `05:10`, `06:02`, `08:39`, `09:02`), with HP draining from contact with small shrine-room enemies; no obvious hazard on-screen in some cases. May be intended difficulty — needs design call on respawn invulnerability/enemy placement.
- **Evidence:** `2026/12/27/06:29-hollow.mp4` (`05:09`–`05:10`, `06:02`, `08:39`, `09:02`), `/workspace/vein-qa/2026-12-27-0619/hollow-vein/f_0509.png`, `mid2.png`
