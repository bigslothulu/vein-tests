# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 16:21 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 1 Minor
**Performance:** 90 FPS met on average (101.42 FPS) but only 76.08% of frames are within the 11.11 ms budget. 120 FPS target not met (24.85% of frames ≤8.33 ms). Frame rate is down again from 3.6.7 (111.41 FPS) and 3.6.6 (134.34 FPS).

## Build & Run Metadata
- **URL:** https://hollow-vein.apps.grok.bot
- **Build:** **NEW** `3.6.8 THE ROSE-GLASS CRUCIBLE` (title screen). WASM `cavern_bg.wasm` ETag `W/"fd9bc929f790011d30acfda09c1fb32a"`, JS `cavern.js` ETag `W/"ec203011e56f6428e51c2830bc94bed9"`, both last-modified 16:13:52 EST (3.6.7 was `49804268…` / `c872a767…`).
- **Seed:** none exposed
- **Recording Start (ET):** 2026-12-28 16:21:40 EST. Context closed 16:29:52 EST.
- **Active Gameplay Duration:** 481.56 s (~8.0 min), video ~9 s to ~491 s.
- **Video:** `playtest.mp4`, H.264, 960×540, 492.3 s, 12,308 frames, 18.9 MB.
- **Harness:** Headless Chromium, 960×540 viewport and canvas, SwiftShader WebGL, `--disable-frame-rate-limit --disable-gpu-vsync`. Run started right after a previous browser session closed; no other test was running.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (no warnings)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 48,842 rAF frames)
- `avgFps`: **101.42** · `avgFrameMs`: **9.86 ms** (3.6.7: 111.41 / 8.98 ms; 3.6.6: 134.34)
- `p50`: **9.6 ms** · `p95`: **13.3 ms** · `p99`: **15.7 ms** · `max`: **36.1 ms** · `p1LowFps`: 63.69
- **90 FPS budget (≤11.11 ms):** **76.08%** of frames (3.6.7: 91.60%)
- **120 FPS budget (≤8.33 ms):** **24.85%** of frames (3.6.7: 37.30%)
- ≤16.67 ms (60 FPS): 99.47%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. 30-second windows ranged 83.7–122.7 FPS; the slowest windows (210–360 s) were in LANTERN WELL / CISTERN OF THE DROWNED CHOIR.
- The in-game F3 overlay at 00:29 read ~122 FPS / 8.18 ms frame, 27 draws, 361 prims (SPORE GALLERY).

## Gameplay Coverage
- Title showed `3.6.8`. Enter on `DESCEND` started the game; gameplay confirmed at ~00:06 (MOSS SHRINE, HP 5/5).
- **3.6.7 regressions re-checked:** player, enemies, NPCs (ARCHIVIST SCRIBE, BLIND BELL-FOUNDER), shrine ring, and props (LANTERN WELL wheel) all render again (`verify/hollow_tile.png`). F3 overlay works again (00:29). The form box text now sits inside its box on both lines.
- **Rooms (8 unique, 37 transitions):** MOSS SHRINE, SPORE GALLERY, ROOT CROSSING, LANTERN WELL, CISTERN OF THE DROWNED CHOIR, MOSS RELIQUARY, MOLTEN SPAN, CHAIN FOUNDRY.
- **Forms:** VEIN NEEDLE, CENSER GREATBLADE (21 swaps). 16 HP drops and 4 deaths; `R` respawned every time. Tab while dead stayed on the death screen (01:34).
- **Menus:** Escape pause at 07:27 and Tab map at 07:31 opened and closed cleanly.
- **Not exercised:** SHRINE LOADOUT. Enter near the MOSS SHRINE did not open it (state stayed `play/modal:none`); the player was probably not on the shrine, so this is not a finding.

## Issues

### BUG-1 — Title-screen platforms are drawn over the version line
1. **Summary & Severity:** Minor. New in 3.6.8 (on 3.6.7 the title art did not render, so the line was clear).
2. **Build / Commit / Seed:** 3.6.8 / WASM `fd9bc929…` / JS `ec203011…` / no seed
3. **Steps to reproduce:**
   1. Open https://hollow-vein.apps.grok.bot at 960×540.
   2. Look at the title screen before pressing anything.
4. **Expected vs. Actual:** Expected `3.6.8 THE ROSE-GLASS CRUCIBLE` to be fully readable. Actual: a row of four pale background platforms crosses the bottom of `3.6.8 THE`, cutting through the digits.
5. **Evidence:** `playtest.mp4` 00:00–00:05; `title.png`; zoom in `verify/h_title_zoom.png` (3.6.7 for comparison: `verify/h_title_zoom_367.png`).

### Not counted
- There is a clear gap between the `HOLLOW VEIN` title and the version line.
- Form box text fits on both lines, but runs flush to the right border with no padding (`verify/h_form_zooms.png`). Polish nit only.
- The large pink/white/yellow beams in LANTERN WELL come from the lantern wheel and look like intended lighting.
