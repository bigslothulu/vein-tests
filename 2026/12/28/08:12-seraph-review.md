# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 08:12 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** `V11.4.0 THE QUILL OF SERAPHIM` (title screen) — WASM ETag `f749493e…`, JS ETag `70935fec…` (same build as the 07:37 run)
- **Seed:** `72ZLBN58` (debug state; none shown on title, HUD, Map, or Pause)
- **Recording Start (ET):** 2026-12-28 08:12 EST
- **Active Gameplay Duration:** 480.3 s (~8.0 min; MP4 490.6 s, 960×540, 12,265 frames)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 92,804 rAF frames)
- `avgFps`: **193.22** (`avgFrameMs`: **5.18 ms**)
- `p50`: **4.8 ms** · `p95`: **9.3 ms** · `p99`: **11.9 ms** · `max`: **69.5 ms** · `p1LowFps`: 84.03 · `minFps`: 14.39
- **90 FPS budget (`≤11.11 ms`):** **98.37%** of frames
- **120 FPS budget (`≤8.33 ms`):** **91.40%** of frames
- `≤16.67 ms` (60 FPS): 99.90%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. Sub-ms deltas: 2,426 (2.6%).
- These numbers are slightly below the 07:37 run on the same build (200.42 FPS, 92.76% ≤8.33 ms) and the 06:10 run (214.4 FPS, 95.23% ≤8.33 ms).

## Gameplay Coverage
- Title menu was clean. `BEGIN DESCENT` was clicked at `00:06`, and gameplay was confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Rooms (5 unique, 27 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL`, `SALT CRYPT`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` was engaged in `SUNKEN SANCTUM` (boss lasers at `01:23` and `06:00`). Named enemies: `COLOSSUS` (`01:28`) and one at `02:39`.
- **Deaths:** The final debug state recorded 10 deaths. `R` respawn recovered every time.
- **Menus:** Map (`00:36`, `07:27`), Escape-while-map, Pause (`00:40`, `07:31`), and Tab-while-paused all opened and closed cleanly and were legible. No combat text drew over Pause.
- Motion was smooth, with no flicker.

- **Upper `DROWNED CLOISTER`:** From about `04:02` to `04:18`, the player was high in the room (up to `y = 16.99`) after the `SANCTUM ASTROLABE GRAVITY FOLDS` event. This upper area has a darker, sparse background, while the HUD, player, and green platforms remained visible. The camera followed the player back down, and the player entered `SINGING WELL` at `04:21`. This is not a rendering failure.
- **`CONCLAVE TURF WAR`:** The banner was absent in `DROWNED CLOISTER` at `03:13` and visible in `NAVE GATE` at `03:45`. Per the developer, the banner clears on room transitions and appears whenever two or more live roaming Conclave bosses are in the current room, including off-screen bosses. Not counted as an issue.

## Issues
None found this run.
