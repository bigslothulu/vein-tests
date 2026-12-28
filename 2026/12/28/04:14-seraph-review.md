# Seraph Vein — Uncapped-FPS Playtest Review (2026-12-28 04:14 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 1 Minor + 2 Needs Design Review

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** `V11.3.0 THE QUILL OF SERAPHIM` (title screen) — WASM ETag `80eefe89…`, JS ETag `75ecde9d…` (**new build**; last run was WASM `a070406f…`)
- **Seed:** none shown on title, HUD, Map, or Pause this build
- **Recording Start (ET):** 2026-12-28 04:14 EST
- **Active Gameplay Duration:** 480.4 s (~8.0 min; MP4 493.0 s, 960×540, 12,325 frames)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 98,152 rAF frames)
- `avgFps`: **204.33** (`avgFrameMs`: **4.89 ms**)
- `p50`: **4.6 ms** · `p95`: **8.8 ms** · `p99`: **11.4 ms** · `max`: **52.9 ms** · `p1LowFps`: 87.72 · `minFps`: 18.9
- **90 FPS budget (`≤11.11 ms`):** **98.83%** of frames
- **120 FPS budget (`≤8.33 ms`):** **93.41%** of frames
- `≤16.67 ms` (60 FPS): 99.94%
- **Stalls:** **0 >100 ms**, **0 >250 ms** (last run: 570 / 386). Sub-ms deltas: 2,905 (3.0%).
- Frame delivery improved a lot on this build. The stall-and-burst pattern from earlier runs is gone.

## Gameplay Coverage
- Title menu options were legible, but the title screen appeared as a dark, centered panel with side margins. `BEGIN DESCENT` was clicked at `00:07`, and gameplay was confirmed at `00:09` (`NAVE GATE`, HP 6/6).
- **Rooms (4 unique, 28 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`, `SINGING WELL`.
- **Stances seen:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS`.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` in `SUNKEN SANCTUM` was engaged several times. It ended the run at 46/46 HP: the scripted attacks never landed damage.
- **Named enemies:** `COLOSSUS` (`01:28`), `GREGARIUS` (`02:39`, `07:31`).
- **Deaths:** Telemetry caught 2 death screens (`02:02`, `06:04`), and `R` respawn worked both times. The video shows more `FALLEN` screens (for example `01:23`, `02:36`, `03:43`), and every respawn recovered.
- **Menus:** Map (`00:36`, `07:27`), Escape-while-map, Pause (`00:41`, `07:30`), and Tab-while-paused all opened and closed cleanly and were legible.
- The previous Minor (combat text drawing over Pause) **could not be re-checked**: no floating world text was on screen at either pause.
- The `SPIKE VEIN` label at `03:13` in `DROWNED CLOISTER` was a single label.
- `GRAVITY RESTORED` (`04:14`) and other banners stacked cleanly. No flicker, black frames, or shader breakage. Motion was smooth.

## Issues

### 1. `CONCLAVE TURF WAR` banner persists across rooms and deaths — Needs Design Review (still present)
1. **Summary & Severity:** After the encounter starts (`02:38`), the `CONCLAVE TURF WAR` title and `TWO SERAPHS SHARE THIS CHAMBER` subtitle keep showing after room transitions and respawns. Needs Design Review: it could be an intended run-wide indicator.
2. **Build / Seed:** `V11.3.0`, WASM `80eefe89…`; no seed displayed.
3. **Steps to Reproduce:**
   1. Start a run and trigger the Conclave encounter (about 2.5 min in this run).
   2. Continue playing and return to `NAVE GATE` after a death.
4. **Expected vs. Actual:** Expected the banner to stay in its chamber or fade. Actual: it is still on screen at `03:45` (`NAVE GATE`). At `03:13`, in `DROWNED CLOISTER`, the banner was not visible.
5. **Evidence:** `04:14-seraph.mp4` at `02:38`, `03:13`, `03:45`; frame `verify/s_225.png`.

### 2. Bottom-center text lines overlap — Minor
1. **Summary & Severity:** `TWO SERAPHS SHARE THIS CHAMBER` overlaps the `E / U` prompt for `DROWNED CLOISTER` — Minor.
2. **Build / Seed:** `V11.3.0`, WASM `80eefe89…`; no seed displayed.
3. **Steps to Reproduce:**
   1. Trigger the Conclave encounter.
   2. Return to `NAVE GATE` and stand near the doorway to `DROWNED CLOISTER` while the Conclave subtitle is visible.
4. **Expected vs. Actual:** Expected both lines to be separately legible. Actual: at `03:45`, the two bottom-center lines overlap and are difficult to read.
5. **Evidence:** `04:14-seraph.mp4` at `03:45`; frame `verify/s_225.png`.

### 3. Background artwork is much simpler than in V11.2.1 — Needs Design Review
1. **Summary & Severity:** The detailed background textures and lighting seen in the previous build are absent throughout this recording, and the title screen is a mostly plain dark panel — Needs Design Review (could be an intentional performance change).
2. **Build / Seed:** `V11.3.0`, WASM `80eefe89…`; no seed displayed.
3. **Steps to Reproduce:**
   1. Load `V11.3.0` at 960×540 and start a run.
   2. Compare the title screen and rooms with the `02:18-seraph.mp4` recording of `V11.2.1`.
4. **Expected vs. Actual:** Expected the previous level of visual detail unless the art was intentionally simplified. Actual: backgrounds are mostly flat colors with simple geometric shapes. The pause menu shows `QUALITY PERFORMANCE`.
5. **Evidence:** `04:14-seraph.mp4` title screen and gameplay; `seraph-vein/title.png`, `verify/s_225.png`.

## Notes (not bugs)
- Around `02:51–03:00` the harness pushed the player into the left wall of `NAVE GATE` (x=11). It is solid collision, not a soft-lock, and jump/dash recovered.
