# Hollow Vein — QA Playtest Review (2026-12-27 18:22 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.6.2 THE ROSE-GLASS CRUCIBLE` (title text; was `3.6.1` at 16:24 — new `cavern_bg.wasm` ETag `444cfa34…`, HTML ETag `646135fd…` unchanged) | Seed: not exposed
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 481.9s scripted loop / 492.6s recording)
**Video:** `2026/12/27/18:22-hollow.mp4` (11.0 MB, 960×540, 492.6s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:12).

## Perf & Stability
- **FPS:** avg **57.91** | min 3.53 | p5 59.52 | median 59.88. Per-30s windows 54.9–59.5.
- **Stalls (>250ms):** 1 (283ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 244 polls.
  - Modes seen: `title`, `play`, `dead`, `pause` (map seen via `Tab` at 07:28).
  - Rooms (6): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR` (24 room entries).
  - Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Abilities: none unlocked. No boss encountered.
  - Deaths: `deaths` counter went 0→5; death screens `THE VEIL CLOSES · R TO RISE AGAIN` at 03:22, 05:11 (`CISTERN OF THE DROWNED CHOIR`) and 07:31–07:43 (`DASH CHASM`), all pit falls. Every `R` respawn returned to `play`.

## What Worked
- **Start:** title `3.6.2 THE ROSE-GLASS CRUCIBLE` → `Enter` on `DESCEND` → `play` in `MOSS SHRINE` at 00:09.
- **Pause (07:24–07:26)** and **map** `CARTOGRAPHER'S PARCHMENT` (07:28–07:30) opened and closed cleanly.
- **Room transitions** instant and clean; camera tracked the player; no wall/floor clipping seen.
- **Pit falls now show a death card** (in 16:24 they reset with no card) — consistent this run.
- **Event text seen:** `THE MOSS REMEMBERS EVERY FOOTFALL`, NPC lines (`ARCHIVIST SCRIBE`, `BLIND BELL-FOUNDER`, `HOLLOW PILGRIM`), `THE BELL OPENS A SIGHTLINE`, `THE CHASM NEEDS A DASH`, `CENSER FAILS`, `INK PURIFIED`.
- `F3` debug overlay (00:29–00:30) is expected harness output.
- **White blob after `CENSER FALLS` (Minor from 16:24):** not seen this run.

## Bug Repro Packs

### 1. `THE BELL OPENS A SIGHTLINE` banner draws over floor geometry and the controls line at the bottom of `LANTERN WELL` — Minor
- **Build / Commit / Seed:** `3.6.2 THE ROSE-GLASS CRUCIBLE` | Seed not exposed
- **Steps to Reproduce:**
  1. Start a run and travel to `LANTERN WELL`.
  2. Ring/trigger the bell so `THE BELL OPENS A SIGHTLINE` appears (03:13, 04:40).
  3. Look at the bottom-center of the screen.
- **Expected vs. Actual:**
  - Expected: the banner sits on its own backing panel, clear of geometry and the controls hint.
  - Actual: the banner text is drawn straight over the floor line and crowds the controls hint, making it hard to read (03:13–03:15, 04:40–04:41).
- **Evidence:** `2026/12/27/18:22-hollow.mp4` (03:13–03:15); frame `/workspace/vein-qa/2026-12-27-1810/hollow-vein/f_194.png`

## Not Verified
- **Shrine loadout:** `ENTER · LOADOUT` prompt seen at shrines (01:00, 03:25, 05:14) but the modal was never opened this run.
- `videoReview` also reported an `ENTER SHRINE` prompt overlapping the bottom-right HUD at 05:35; not confirmed with an extracted frame.
