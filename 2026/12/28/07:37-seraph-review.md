# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 07:37 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor
**Needs Design Review:** 1 (`CONCLAVE TURF WAR` banner visible in `NAVE GATE` after leaving `DROWNED CLOISTER`)

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** `V11.4.0 THE QUILL OF SERAPHIM` (title screen). WASM ETag `f749493e…`, JS ETag `70935fec…`. This is a **new build**; the 06:10 run used WASM `559fb289…` / JS `5d1f9506…` (`V11.3.1`).
- **Seed:** `72ZLBN58` (debug state; none shown on the title, HUD, Map, or Pause)
- **Recording Start (ET):** 2026-12-28 07:37 EST (`recordingStartET_HHMM` = `07:37`, wall clock 07:37:57 EST)
- **Active Gameplay Duration:** 481.5 s (~8.0 min). The MP4 is 493.0 s, 960×540, 12,325 frames.
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. `BEGIN DESCENT` clicked at `00:07`; gameplay confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 96,502 rAF frames)
- `avgFps`: **200.42** (`avgFrameMs`: **4.99 ms**)
- `p50`: **4.7 ms** · `p95`: **9.0 ms** · `p99`: **12.2 ms** · `max`: **71.4 ms** · `p1LowFps`: 81.97 · `minFps`: 14.01
- **90 FPS budget (`≤11.11 ms`):** **98.39%** of frames
- **120 FPS budget (`≤8.33 ms`):** **92.76%** of frames
- `≤16.67 ms` (60 FPS): 99.77%
- **Stalls during active gameplay:** **0 >100 ms**, **0 >250 ms**. Sub-ms deltas: 2,780 (2.9%).
- Versus the 06:10 run (214.38 FPS, 4.66 ms, 99.14% ≤11.11 ms, 95.23% ≤8.33 ms): average frame rate is about 6.5% lower, but the average is still well above 120 FPS and there were no stalls over 100 ms. This is a modest performance dip on this software-rendered harness, not a functional regression.

## Gameplay Coverage
- The title menu was clean and showed `V11.4.0 THE QUILL OF SERAPHIM`.
- **Rooms (4 unique, 27 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, and `SINGING WELL`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged in `SUNKEN SANCTUM` at `01:12`, `02:52`, `04:06`, `04:42`, `06:06`, and `07:06`. `SANCTUM ASTROLABE GRAVITY FOLDS` (`04:42`) looks intended.
- **Deaths:** End state `archivist.deaths` = 10. The harness detected 7 death screens (`01:58`, `02:11`, `02:36`, `03:37`, `04:14`, `05:14`, `07:01`), and `R` respawn recovered every time. The `FALLEN` card was legible.
- **Menus:** Map (`00:35`, `07:27`), Escape-while-map (`00:37`), Pause (`00:40`, `07:30`), and Tab-while-paused (`00:41`) all opened and closed cleanly and were legible. The late Pause came after combat in `NAVE GATE` and was clean.
- **Re-checks:**
  - The bottom-center overlap between `TWO SERAPHS SHARE THIS CHAMBER` and the doorway prompt **did not reproduce**: at `04:56`, the subtitle sat at center, separate from any prompt.
  - Combat text over Pause **did not reproduce**.
- There was no flicker, no black frames, and no shader breakage.

## Issues
### `CONCLAVE TURF WAR` banner visible in `NAVE GATE` — Needs Design Review
1. Summary & Severity: The Conclave banner and the subtitle `TWO SERAPHS SHARE THIS CHAMBER` were on screen while the HUD read `SUNKEN NAVE × NAVE GATE`. Needs Design Review (previously flagged, and not reproduced at 06:10).
2. Build: `V11.4.0`, WASM `f749493e…`, seed `72ZLBN58`.
3. Steps to reproduce:
   1. Start a run and reach the Conclave encounter in `DROWNED CLOISTER` (banner visible at `04:56`).
   2. Move into `NAVE GATE` (polls log `NAVE GATE` at `05:01.7`; the `05:00` frame already shows that room).
4. Expected: the banner clears when leaving the Conclave chamber, if that is the intended behavior. Actual: at `05:00`, `05:02`, and `05:05`, `CONCLAVE TURF WAR` was still displayed in `NAVE GATE`, with the subtitle also present at `05:00` and `05:02`. It was readable, with no overlap. The banner was also still up in `NAVE GATE` at `07:22` (`verify/full_442.png`).
5. Frames: `verify/full_296.png`, `verify/full_300.png`, `verify/full_302.png`, `verify/full_305.png`.

## Notes (not bugs)
- Foreground pillars sometimes cover part of the boss name `VESPER-PUPPET OF THE CHOIR` (for example `01:12` and `04:42`). The same thing appears in the 06:10 recording, so it is not new in `V11.4.0`.
- On the early Map (`00:36`), the `SERAPH` and `WRAITH` labels sit close together but are both readable.
