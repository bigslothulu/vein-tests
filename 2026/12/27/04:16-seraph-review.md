# Seraph Vein — QA Playtest Review (2026-12-27 04:16 EST)

**Status:** FAIL — 0 Critical, 1 Major, 2 Minor
**Target:** https://seraph-vein.apps.grok.bot
**Build / Commit / Seed:** `V6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58` (HTML Last-Modified Dec 27, 2026 01:42 EST; `seraph_vein.js` 02:29 EST; `seraph_vein_bg.wasm` 02:30 EST — unchanged since 02:31 EST run)
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 600.8s real-time loop / 612.12s recording)
**Video:** `2026/12/27/04:16-seraph.mp4` (36.2 MB, 15,303 frames, 25 fps, 960×540)

## Perf & Stability
- **Resolution:** 960×540 (canvas 960×540, DPR 1)
- **FPS:** avg 24.97 | min 2.4 | p5 11.99 | median 30.03
- **Stalls (>250ms):** 54 (0.4%; 37 after 60s; max frame delta 416.7ms)
- **FPS per 30s window:** 24.88, 20.42, 26.69, 24.96, 27.26, 26.85, 26.12, 25.9, 26.2, 25.33, 25.66, 24.15, 25.99, 24.87, 23.93, 22.83, 24.71, 27.44, 24.07, 22.02, 22.36
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console Warnings (1):** `No available adapters.` (SwiftShader fallback)
- **Console Info (1):** `GPU ready backend=Gl present=Fifo format=Rgba8UnormSrgb`
- **Debug Global:** `window.__GAME_DEBUG__` exposed. Rooms visited in `SUNKEN NAVE`: `NAVE GATE` (0), `DROWNED CLOISTER` (1), `SINGING WELL` (3). Stances: `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS` (sub-stances: `GILDED VESPERS`, `BLOOD-ECLIPSE`, `SOLAR DAWN`). Explore steps: 190 (11 direction flips). Deaths respawned cleanly via `R` at `05:02` and `06:15` (additional `FALLEN` transitions observed in video around `04:00`, `06:14`, `07:24`, `08:04`, `09:06`).

## Visual & Gameplay Verification (`videoReview` + Screenshot Audit)
- Smooth movement, jumps, dashes, combat, stance switching, and `FALLEN` → `R` respawn transitions with zero crashes, z-fighting, black frames, or soft-locks.
- `Tab` while `PAUSED` (`00:46`) keeps `PAUSED` stable with no overlay stacking.
- Note (polish / Needs Design Review): During `BLOOD-ECLIPSE` (`~02:05`), the red tint slightly reduces visual contrast but terrain, player, HUD, and hazards remain legible; the stylized pixel font renders `S` with a slight vertical bar resembling `$` (e.g., `SUNKEN NAVE`, `VESPER BLADE`).
- Note (input flow): Pressing `Escape` while `VEIN MAP` is open (`00:39`) transitions directly to `PAUSED` rather than returning to gameplay (same as previous run).

## Bug Repro Packs

### 1. Title screen footer control hint overlaps `CONTROLS AND ABILITIES` — Major
- **Build / Commit / Seed:** `V6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Load `https://seraph-vein.apps.grok.bot` at `960×540`.
  2. Inspect the bottom menu line inside the centered title card.
- **Expected vs. Actual:** Expected `CONTROLS AND ABILITIES` and any footer control-hint line to sit cleanly on separate rows with readable padding. Actual: Smaller centered footer text renders directly on top of `CONTROLS AND ABILITIES` on the exact same vertical line, making both strings unreadable.
- **Evidence:** `2026/12/27/04:16-seraph.mp4` (`00:02`), `/workspace/vein-qa/2026-12-27-0416/seraph-vein/frame_02s.png`, `title_menu_crop.png`

### 2. `PAUSED` menu defaults highlight to `CHOIR OF TRIALS` instead of `RESUME` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Start gameplay in `SUNKEN NAVE`.
  2. Press `Escape` to open `PAUSED` (either directly or while `VEIN MAP` is open).
- **Expected vs. Actual:** Expected `RESUME` to be selected by default so pressing `Enter` returns to gameplay. Actual: `CHOIR OF TRIALS` is highlighted by default (6th item of 10), unchanged from the 02:31 EST run.
- **Evidence:** `2026/12/27/04:16-seraph.mp4` (`00:40`, `00:44`, `09:32`), `/workspace/vein-qa/2026-12-27-0416/seraph-vein/mid2.png`, `mid3.png`

### 3. Radial/cone-shaped environmental light bleeds through `VEIN MAP` and `PAUSED` overlays — Minor (Needs Design Review)
- **Build / Commit / Seed:** `V6.0 CATACLYSMIC CANTICLE` | Seed `72ZLBN58`
- **Steps to Reproduce:**
  1. Enter gameplay in `SUNKEN NAVE` and open `VEIN MAP` (`Tab`/`M`) or `PAUSED` (`Escape`).
  2. Inspect the dark backdrop across the lower half and right/bottom viewport edges.
- **Expected vs. Actual:** Expected uniform dimming behind full-screen modal overlays (unless atmospheric bleed is intentional). Actual: Sharp cone-shaped radial lights bleed directly across the dark overlay on both `VEIN MAP` (`00:37`, `09:28`) and `PAUSED` (`00:40`, `00:44`), including through the semi-transparent `PAUSED` panel, and raw cyan room edge strips remain visible along the right/bottom borders of `VEIN MAP` (`09:28`).
- **Evidence:** `2026/12/27/04:16-seraph.mp4` (`00:37`, `00:40`, `00:44`, `09:28`), `/workspace/vein-qa/2026-12-27-0416/seraph-vein/mid1.png`, `mid2.png`, `mid3.png`, `mid4.png`
