# Hollow Vein — QA Playtest Review (2026-12-27 20:26 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.6.3 THE ROSE-GLASS CRUCIBLE` (title text; was `3.6.2` at 18:22 — new `cavern_bg.wasm` ETag `7c635803…`, HTML ETag `646135fd…` unchanged) | Seed: not exposed
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 480.3s scripted loop / 491.5s recording)
**Video:** `2026/12/27/20:26-hollow.mp4` (12.0 MB, 960×540, 491.5s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:10).

## Perf & Stability
- **FPS:** avg **57.50** | min 4.0 | p5 59.52 | median 59.88. Per-30s windows 54.2–59.8.
- **Stalls (>250ms):** 0 (max frame 250ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 244 polls.
  - Modes seen: `title`, `play`, `dead`, `pause` (map via `Tab` at 07:29).
  - Rooms (9, up from 6): `MOSS SHRINE`, `SPORE GALLERY`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOLTEN SPAN`, `CHAIN FOUNDRY`, `MOSS RELIQUARY`, `ROOT CROSSING`, `DASH CHASM` (35 room entries).
  - Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Abilities: none unlocked. No boss encountered.
  - Deaths: counter 0→3; death screens at 01:30 (`CHAIN FOUNDRY`), 02:11 (`MOLTEN SPAN`), 06:13 (`CHAIN FOUNDRY`), all floor hazards. Every `R` respawn returned to `play`.

## What Worked
- **Start:** title `3.6.3 THE ROSE-GLASS CRUCIBLE` → `Enter` on `DESCEND` → `play` in `MOSS SHRINE` at 00:09.
- **Pause (07:26–07:28)** and **map** `CARTOGRAPHER'S PARCHMENT` (07:29–07:31) opened and closed cleanly.
- **Room transitions** instant and clean; camera tracked smoothly; no wall/floor clipping seen.
- **Event text seen:** `LOAD-BEARING STONE`, `CATHEDRAL GLASS`, `A RELIQUARY OPENS`, `PRISM SEAL OPEN`, `CHIME-COG ROSE HELD`, `PRISM PARRY`, `CENSER FALLS` / `VAULT OPEN`, `THE CHASM NEEDS A DASH`.
- `F3` debug overlay (00:29–00:30) is expected harness output.

## Bug Repro Packs

### 1. `THE BELL OPENS A SIGHTLINE` banner still draws over room geometry in `LANTERN WELL` — Minor (still present; banner moved from bottom to upper-center)
- **Build / Commit / Seed:** `3.6.3 THE ROSE-GLASS CRUCIBLE` | Seed not exposed
- **Steps to Reproduce:**
  1. Start a run and travel to `LANTERN WELL`.
  2. Trigger the bell so `THE BELL OPENS A SIGHTLINE` appears (03:21, 05:13, 07:48).
  3. Look at the banner.
- **Expected vs. Actual:**
  - Expected: the banner sits clear of geometry, or on its own backing.
  - Actual: in 3.6.3 the banner now has a bordered dark backing box and moved cleanly off the bottom controls line (much easier to read), though in the upper-center it still overlaps the bell ring and sightline beam (03:21–03:23, 05:13–05:14, 07:48–07:49).
- **Evidence:** `2026/12/27/20:26-hollow.mp4` (03:21–03:23); frame `/workspace/vein-qa/2026-12-27-2010/hollow-vein/f_202.png`

## Not Verified
- **Shrine loadout:** the `ENTER · LOADOUT` prompt shows at `MOSS SHRINE` on respawn (01:33, 06:16), but the modal was never opened this run.
