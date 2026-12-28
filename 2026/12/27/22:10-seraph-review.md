# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-27 22:10 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor + 1 Needs Design Review (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** WASM ETag `a070406f…` (unchanged from 20:43 EST, `V11.2.1 THE QUILL OF SERAPHIM`); JS ETag `24e4e1b6…`
- **Seed:** `72ZLBN58`
- **Recording Start (ET):** 2026-12-27 22:10 EST
- **Active Gameplay Duration:** 482.8 s (~8.0 min; MP4 502.5 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 console errors, 0 page errors, 0 failed requests, 0 WebGL context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 45,039 rAF frames)
- `avgFps`: **93.29** (`avgFrameMs`: **10.72 ms**)
- `p50FrameMs`: **2.9 ms** (skewed by 18,019 post-stall `<1 ms` rAF bursts)
- `p95FrameMs`: **15.1 ms** · `p99FrameMs`: **115.3 ms** · `maxFrameMs`: **1556.3 ms** · `p1LowFps`: 8.67
- **90 FPS budget (`≤11.11 ms`):** **83.35%** of frames
- **120 FPS budget (`≤8.33 ms`):** **58.77%** of frames
- `≤16.67 ms` (60 FPS): 95.91%
- **Stalls:** 490 >100 ms, **385 >250 ms** (same periodic pattern as 20:43 under uncapped flags)

## Gameplay Coverage
- Title menu rendered cleanly `00:00–00:09`; `BEGIN DESCENT` clicked, gameplay confirmed at `00:10` (`NAVE GATE`, HP 6/6).
- **Rooms visited (4 unique):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SALT CRYPT` (17 transitions).
- **Boss:** `VESPER-PUPPET OF THE CHOIR` engaged in `SUNKEN SANCTUM` at `01:41–02:10` and `05:00–05:22`.
- **Deaths:** 6 (`archivist.deaths` at end of run). The exploration loop detected deaths at `02:11`, `03:40`, `04:08`, `05:23`, and `05:46`; `R` respawned the player on the first press each of those five times.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Menus:** Map (`00:40–00:48`, `07:35–07:41`) and Pause (`00:54–01:02`, `07:43–07:45`) opened and closed cleanly.
- **Gravity fold:** `SANCTUM ASTROLABE GRAVITY FOLDS` rotates the world at `05:50–06:04` and `08:15–08:21`, then `GRAVITY RESTORED`; HUD stays upright. Looks intended.
- Previous Minor (overlapping `SPIKE VEIN` labels in `DROWNED CLOISTER`) was not observed in the checked frames; a single legible label shows at `06:40`. The build is unchanged.

## Issues

### 1. `CONCLAVE TURF WAR` banner persists across rooms and deaths for ~1.5 min — Needs Design Review
1. **Summary & Severity:** The center-top `CONCLAVE TURF WAR` / bottom `TWO SERAPHS SHARE THIS CHAMBER` event text keeps showing after leaving the chamber, across `NAVE GATE` ↔ `DROWNED CLOISTER` transitions — Needs Design Review (could be an intended ongoing run-wide event).
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:**
   1. Start a run with `BEGIN DESCENT`, play ~4 min, and trigger the Conclave turf-war event (a `CERBERUS`-tagged enemy appears around `04:24`).
   2. Move between `NAVE GATE` and `DROWNED CLOISTER`.
   3. Watch the top-center and bottom-center text.
4. **Expected vs. Actual:** Expected the banner to be scoped to its chamber or fade after a few seconds. Actual: it shows on and off from `~05:50` to `~07:30` in both rooms (`06:28`, `06:50`, `07:00`, `07:15`, `07:30`) and at one point stacks with `MIRROR-ARCH NO LOAD SCREEN` (`06:40`). It's gone by `07:37` (map) and `08:05`. It never blocks gameplay.
5. **Evidence:** Frames pulled from `22:10-seraph.mp4` at `05:52`, `06:28`, `06:40`, `07:00`, `07:15`, `07:30`.

### 2. Periodic rAF stalls under `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 385 rAF stalls over 250 ms, with held video frames, under the uncapped flags on SwiftShader — Needs Design Review (most likely a Chromium/SwiftShader artifact, not a game regression).
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58` (same build had 0 stalls at 20:17 under the default 60 Hz cap).
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + `--disable-frame-rate-limit --disable-gpu-vsync` and record gameplay.
4. **Expected vs. Actual:** Expected steady frames above 60 FPS. Actual: a ~0.5 s stall roughly every 1.2 s, followed by bursts of `<1 ms` rAF frames (p99 115.3 ms, max 1556.3 ms).
5. **Evidence:** `telemetry.json` (`stallsOver250ms`, `fpsBy30sWindow`) and `22:10-seraph.mp4`.
