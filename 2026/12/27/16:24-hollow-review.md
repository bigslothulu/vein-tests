# Hollow Vein — QA Playtest Review (2026-12-27 16:24 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor (1 Needs Design Review)
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.6.1 THE ROSE-GLASS CRUCIBLE` (title text; was `3.6` at 14:23 — new `cavern_bg.wasm` ETag `96f4d087…`, HTML ETag `646135fd…` unchanged) | Seed: not exposed
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 482.6s scripted loop / 493.5s recording)
**Video:** `2026/12/27/16:24-hollow.mp4` (11.0 MB, 960×540, 493.5s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:12).

## Perf & Stability
- **FPS:** avg **57.40** | min 2.14 | p5 59.52 | median 59.88. Per-30s windows 54.1–60.0.
- **Stalls (>250ms):** 1 (467ms at startup).
- **Console Errors:** 0 (1 warning: `No available adapters.`) | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 245 polls.
  - Modes seen: `title`, `play`, `dead`, `pause` (map seen via `Tab` at 07:31).
  - Rooms (6): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR` (27 room entries).
  - Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Abilities: none unlocked. No boss encountered.
  - Deaths: 4 death screens (03:44, 03:55, 04:21, 06:47); the `deaths` counter went 0→4 correctly and every `R` respawn returned to `play`.

## What Worked
- **Start:** title `3.6.1 THE ROSE-GLASS CRUCIBLE` → `Enter` on `DESCEND` → `play` in `MOSS SHRINE` at 00:09.
- **Pause (07:25–07:27)** and **map** `CARTOGRAPHER'S PARCHMENT` (07:29–07:32) opened and closed cleanly. `Tab` on the death screen kept the death modal (no overlap).
- **Room edges:** the player stops at `x≈41` / `x≈1495–1527` on room walls — normal boundaries, no clipping out.
- **Event text seen:** `THE MOSS REMEMBERS EVERY FOOTFALL`, `CATHEDRAL GLASS`, `THE BELL OPENS A SIGHTLINE`, `THE CHASM NEEDS A DASH`, `CHIME-COG ROSE HELD`, `CENSER FALLS` / `VAULT OPEN`, `HEAL BASIN`, `INK PURIFIED`.
- `F3` debug overlay (00:29–00:30) is expected harness output.

## Awareness (not counted)
- **Pit falls in `DASH CHASM` (01:31, 05:15):** `videoReview` saw the player fall off-screen and respawn with no death card; the harness did not see `dead` mode then. Probably intended pit-reset behavior (Needs Design Review if every fall should count as a death).
- **`INK PURIFIED` at 07:07:** `videoReview` reports the player shattering and instantly respawning on the `SPORE GALLERY` floor hazard instead of a death card. Not frame-verified.
- `videoReview` reports the pause background isn't dimmed much (07:25). Not confirmed with an extracted frame.

## Bug Repro Packs

### 1. Large white blob covers the bottom-right of `ROOT CROSSING` after `CENSER FALLS · VAULT OPEN` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `3.6.1 THE ROSE-GLASS CRUCIBLE` | Seed not exposed
- **Steps to Reproduce:**
  1. Start a run and go right from `MOSS SHRINE` through `SPORE GALLERY` into `ROOT CROSSING`.
  2. Trigger `CENSER FALLS` / `VAULT OPEN` (05:36–05:37) and watch the floor area to the right of the player.
- **Expected vs. Actual:**
  - Expected: the falling censer / vault effect reads as a clear object or particle burst.
  - Actual: a large solid white shape sits over the floor geometry near the bottom-right HUD panel for ~2s (05:38–05:40), hiding the platforms under it. It may be an intended impact flash, so it needs a design call.
- **Evidence:** `2026/12/27/16:24-hollow.mp4` (05:38–05:40), `/workspace/vein-qa/2026-12-27-1610/hollow-vein/f_339.5.png` (blob) vs `f_338.png` (before)

## Not Verified
- **Shrine loadout:** the `ENTER · LOADOUT` prompt appears at the `DASH CHASM` shrine (e.g., 03:54), but the harness's `Enter` press at 00:29 happened outside an active shrine prompt, so the modal was never opened. No shrine findings this run.
- **Room label drawn over geometry** (Minor from 14:23): **verified fixed** in `3.6.1` — `ROOT CROSSING` now renders inside a bordered dark backing panel (`f_339.5.png`).
