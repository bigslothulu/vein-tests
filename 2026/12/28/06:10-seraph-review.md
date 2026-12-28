# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 06:10 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** `V11.3.1 THE QUILL OF SERAPHIM` (title screen). WASM ETag `559fb289…`, JS ETag `5d1f9506…`. This is a **new build**; the 04:14 run used WASM `80eefe89…`.
- **Seed:** `72ZLBN58` (debug state; none shown on the title, HUD, Map, or Pause)
- **Recording Start (ET):** 2026-12-28 06:10 EST
- **Active Gameplay Duration:** 480.8 s (~8.0 min). The MP4 is 491.2 s, 960×540, 12,280 frames.
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 103,067 rAF frames)
- `avgFps`: **214.38** (`avgFrameMs`: **4.66 ms**)
- `p50`: **4.5 ms** · `p95`: **8.3 ms** · `p99`: **10.9 ms** · `max`: **81.7 ms** · `p1LowFps`: 91.74 · `minFps`: 12.24
- **90 FPS budget (`≤11.11 ms`):** **99.14%** of frames
- **120 FPS budget (`≤8.33 ms`):** **95.23%** of frames
- `≤16.67 ms` (60 FPS): 99.93%
- **Stalls during active gameplay:** **0 >100 ms**, **0 >250 ms**. Sub-ms deltas: 3,141 (3.0%).
- All of these are slightly better than the 04:14 run (204.3 FPS, 93.41% ≤8.33 ms).

## Gameplay Coverage
- The title menu was clean. `BEGIN DESCENT` was clicked at `00:07`, and gameplay was confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Rooms (4 unique, 28 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, and `SALT CRYPT`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Pickup:** `MAX HP UP` in `SALT CRYPT` at `01:34` raised max HP to 7. The 7th pip draws cleanly.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged in `SUNKEN SANCTUM` at `01:18`, `04:07`, and `06:06`. `SANCTUM ASTROLABE GRAVITY FOLDS` (`02:49`) looks intended.
- **Deaths:** Telemetry recorded 10 deaths from the boss, hazards, and enemies (for example `01:18`, `03:37`, `07:00`, `08:05`). `R` respawn recovered every time.
- **Menus:** Map (`00:36`, `07:27`), Escape-while-map, Pause (`00:41`, `07:31`), and Tab-while-paused all opened and closed cleanly and were legible.
- **Re-checks:**
  - The `CONCLAVE TURF WAR` banner persistence (Needs Design Review last run) **did not reproduce**: the banner was absent after entering `DROWNED CLOISTER` at `02:38`.
  - The previous bottom-center overlap between `TWO SERAPHS SHARE THIS CHAMBER` and the doorway prompt **did not reproduce**: at `02:49`, the Conclave subtitle appeared at top-center directly under the turf banner.
  - The earlier combat-text-over-Pause Minor **did not reproduce**: Pause at `07:29`, right after a `SERAPH STRIKE`, was clean.
- There was no flicker, no black frames, and no shader breakage. Motion was smooth.

## Issues
None found this run.

## Notes (not bugs)
- Right after one respawn (`07:00`), the harness dashed straight into the water-block hazard. This was scripted input, not a respawn-safety bug.
