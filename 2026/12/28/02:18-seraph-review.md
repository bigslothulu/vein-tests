# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 02:18 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 1 Minor + 1 Needs Design Review (game) + 1 Harness Artifact (Needs Design Review)

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** WASM ETag `a070406f…` / JS ETag `24e4e1b6…` (unchanged; `V11.2.1 THE QUILL OF SERAPHIM`)
- **Seed:** `72ZLBN58`
- **Recording Start (ET):** 2026-12-28 02:18 EST
- **Active Gameplay Duration:** 482.6 s (~8.0 min; MP4 504.2 s, 960×540)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 42,576 rAF frames)
- `avgFps`: **88.23** (`avgFrameMs`: **11.33 ms**)
- `p50`: **1.6 ms** (skewed by 18,572 `<1 ms` post-stall bursts) · `p95`: **16.2 ms** · `p99`: **159.9 ms** · `max`: **1426.5 ms** · `p1LowFps`: 6.25
- **90 FPS budget (`≤11.11 ms`):** **82.32%** of frames
- **120 FPS budget (`≤8.33 ms`):** **62.21%** of frames
- `≤16.67 ms` (60 FPS): 95.24%
- **Burst-merged effective FPS** (frames ≥4 ms only): **~38.3**
- **Stalls:** 570 >100 ms, **386 >250 ms**

## Gameplay Coverage
- Title menu was clean; `BEGIN DESCENT` clicked, and gameplay was confirmed at `00:13` (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, ~14 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` in `SUNKEN SANCTUM` (`01:45`, `03:03`, `04:56`, `06:12`), including `FLOOD SEAL BROKEN — CHANDELIER FALLS` (`03:19`) and `SANCTUM ASTROLABE GRAVITY FOLDS` (`06:16–06:26`; looks intended).
- **Named enemies:** `COLOSSUS` (`01:34`) and `CERBERUS` (`04:46`, `05:35`, `07:30`) in `DROWNED CLOISTER`.
- **Deaths:** 2 (`FALLEN` at `05:20` and `06:54`); respawn worked both times.
- **Menus:** Map (`00:44–00:50`, `07:34–07:40`) was clean; Pause (`00:57–01:03`) was clean; for the second Pause (`07:43–07:44`) see Issue 1.
- `SPIKE VEIN` label was a single, legible label in the sampled `DROWNED CLOISTER` frame (`05:50`).

## Issues

### 1. World combat text draws on top of the Pause menu — Minor (new)
1. **Summary & Severity:** Floating world text (`SERAPH STRIKE` and the `CERBERUS` enemy tag) remains bright over the Pause overlay, and `SERAPH STRIKE` overlaps the `U EXPORT GRAPHIC NOVEL` hint — Minor.
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:**
   1. In `DROWNED CLOISTER`, hit `CERBERUS` so `SERAPH STRIKE` pops up.
   2. Press `Escape` right away to pause.
4. **Expected vs. Actual:** Expected the pause overlay to hide or dim all world text. Actual: bright `SERAPH STRIKE` text overlaps `U EXPORT GRAPHIC NOVEL`, and the `CERBERUS` tag remains visible to its left (`07:43–07:44`).
5. **Evidence:** Full-resolution frame pulled from `02:18-seraph.mp4` at `07:43`.

### 2. `CONCLAVE TURF WAR` banner persists across rooms and deaths — Needs Design Review (still present)
1. **Summary & Severity:** After the encounter starts (`04:31`), `CONCLAVE TURF WAR` / `TWO SERAPHS SHARE THIS CHAMBER` keeps showing in `NAVE GATE` and `DROWNED CLOISTER` and through deaths until the run ends — Needs Design Review (it could be an intended run-wide indicator).
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:** Trigger the Conclave encounter in `DROWNED CLOISTER` (about 4.5 min in), then move between rooms and die once.
4. **Expected vs. Actual:** Expected the banner to stay in its chamber or fade. Actual: it reappears throughout `04:31–08:23` (for example `06:54` in `DROWNED CLOISTER` and `08:20` in `NAVE GATE`).
5. **Evidence:** Frames pulled from `02:18-seraph.mp4`.

### 3. Periodic rAF stalls under uncapped flags — Needs Design Review (Harness Artifact)
1. **Summary & Severity:** 386 rAF stalls over 250 ms, followed by `<1 ms` bursts, on SwiftShader with `--disable-frame-rate-limit --disable-gpu-vsync` — Needs Design Review.
2. **Build / Seed:** WASM `a070406f…` / `72ZLBN58`.
3. **Steps to Reproduce:** Launch headless Chromium with SwiftShader + the uncapped flags and record gameplay.
4. **Expected vs. Actual:** Expected a steady ≤8.33 ms per frame. Actual: p99 159.9 ms, max 1426.5 ms, ~38 effective FPS.
5. **Evidence:** `telemetry.json` and `02:18-seraph.mp4`.
