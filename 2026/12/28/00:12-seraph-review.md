# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 00:12 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 1 Minor + 1 Needs Design Review (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** WASM ETag `a070406f…` / JS ETag `24e4e1b6…` (unchanged since 20:17 EST; `V11.2.1 THE QUILL OF SERAPHIM`)
- **Seed:** `72ZLBN58`
- **Recording Start (ET):** 2026-12-28 00:12 EST
- **Active Gameplay Duration:** 484.9 s (~8.1 min; MP4 506.3 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 45,765 rAF frames)
- `avgFps`: **94.38** (`avgFrameMs`: **10.60 ms**)
- `p50FrameMs`: **2.2 ms** (skewed by 18,999 post-stall `<1 ms` bursts) · `p95`: **14.5 ms** · `p99`: **118.4 ms** · `max`: **1638.0 ms** · `p1LowFps`: 8.45
- **90 FPS budget (`≤11.11 ms`):** **83.48%** of frames
- **120 FPS budget (`≤8.33 ms`):** **59.18%** of frames
- `≤16.67 ms` (60 FPS): 96.22%
- **Burst-merged effective FPS** (frames ≥4 ms only): **~44.2**
- **Stalls:** 521 >100 ms, **380 >250 ms**

## Gameplay Coverage
- Title menu was clean; `BEGIN DESCENT` clicked, and gameplay was confirmed at `00:13` (`NAVE GATE`, HP 6/6).
- **Rooms (4 unique, ~17 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` in `SUNKEN SANCTUM` (`01:44–02:07`; re-entered briefly at `04:31`).
- **Deaths:** 3 (`FALLEN` at `03:22`, `04:18`, `07:27`); respawn worked every time.
- **Stances:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Menus:** Map (`00:43–00:52`, `07:34–07:41`) and Pause (`00:57–01:05`, `07:44–07:46`) opened and closed cleanly.

## Issues

### 1. Overlapping `SPIKE VEIN` labels in `DROWNED CLOISTER` — Minor (back again; not seen at 22:10)
1. **Summary & Severity:** Two `SPIKE VEIN` hazard labels draw on top of each other in the bottom-left — Minor.
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:**
   1. Start a run and go into `DROWNED CLOISTER`.
   2. Stand near the bottom-left spike hazard.
4. **Expected vs. Actual:** Expected one legible `SPIKE VEIN` label. Actual: two overlapping labels that read as `SPIKESPIKE VEIN` (`04:16`, `04:50`).
5. **Evidence:** Checked on frames pulled from `00:12-seraph.mp4` at `04:16` and `04:50`.

### 2. `CONCLAVE TURF WAR` banner persists across rooms — Needs Design Review
1. **Summary & Severity:** After the turf-war encounter starts in `DROWNED CLOISTER` (`04:23`), the `CONCLAVE TURF WAR` / `TWO SERAPHS SHARE THIS CHAMBER` text keeps showing through room changes and deaths until the run ends (`08:15`). It also stacks with the stance-swap banner (`CHOIR HALBERD` directly below it at `04:50`). Needs Design Review: it could be an intended run-wide event indicator.
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:**
   1. Start a run, reach `DROWNED CLOISTER` and trigger the Conclave encounter (about 4 min in).
   2. Go to `NAVE GATE` and back, and swap stances.
4. **Expected vs. Actual:** Expected the banner to stay in its chamber or fade. Actual: it shows in `NAVE GATE` and `DROWNED CLOISTER` at `05:20`, `06:30`, `07:00` and `08:15`. It hides while menus are open and never blocks play. This time it lasted longer than at 22:10 (about 05:50–07:30).
5. **Evidence:** Frames pulled from `00:12-seraph.mp4` at `04:50`, `05:20`, `06:30`, `07:00`, `08:15`.

### 3. Periodic rAF stalls under `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 380 rAF stalls over 250 ms, followed by bursts of `<1 ms` frames, under the uncapped flags on SwiftShader — Needs Design Review (most likely a Chromium/SwiftShader artifact).
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58` (same build had 0 stalls at 20:17 under the default 60 Hz cap).
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + the uncapped flags and record gameplay.
4. **Expected vs. Actual:** Expected steady frames above 60 FPS. Actual: p99 118.4 ms, max 1638 ms, and ~44 effective FPS once bursts are merged.
5. **Evidence:** `telemetry.json` and `00:12-seraph.mp4`.
