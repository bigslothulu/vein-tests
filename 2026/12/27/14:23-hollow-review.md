# Hollow Vein — QA Playtest Review (2026-12-27 14:23 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.6 THE ROSE-GLASS CRUCIBLE` (**new title** since `3.5`; HTML Last-Modified Dec 27, 2026 14:05 EST, ETag `646135fd…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 482.4s scripted loop / 493.3s recording)
**Video:** `2026/12/27/14:23-hollow.mp4` (10.5 MB, 12,333 frames, 25 fps, 960×540, 493.3s)
**Coverage:** ~8.0 min of real gameplay (00:09–08:13).

## Perf & Stability
- **FPS:** avg **52.58** | min 1.94 | p5 29.94 | median 59.88.
- **Stalls (>250ms):** 1 (517ms at startup).
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0.
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 245 polls.
  - Modes seen: `title`, `play`, `dead`, `pause`.
  - Rooms (6): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR` (20 room entries).
  - Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. Parries: 1.
  - Deaths: 3. The counter went up correctly, and every death respawned with `R`.

## Visual & Gameplay Verification (`videoReview` + extracted frames)
- **Start:** title `3.6 THE ROSE-GLASS CRUCIBLE` → `Enter` → `play` in `MOSS SHRINE` at 00:09.
- **NPC dialogue (00:22–00:25):** `ARCHIVIST SCRIBE`, `BLIND BELL-FOUNDER` and `HOLLOW PILGRIM` lines appeared one at a time with no stacking.
- **Deaths:** green hazard orbs in `CISTERN OF THE DROWNED CHOIR` (03:22–03:26), a pit in `LANTERN WELL` (07:14–07:18) and a pit in `DASH CHASM` (07:31–07:34). All are readable hazards.
- **Pause (07:25):** new `PAUSED` modal with `RESUME`, `RESTART RUN`, `HALL OF ECHOES` and `RETURN TO TITLE`.
- **Map (07:28):** `CARTOGRAPHER'S PARCHMENT` shows a node map plus `INK`, `RELICS`, `SEALS` and `BELLS` counters.
  - `videoReview` reports that neither the pause nor the map background is dimmed. That conflicts with the 12:27 run, which saw the map dimmed, so it is not confirmed (awareness only).
- **Debug overlay (00:29–00:30):** a block of FPS/SIM/WEBGL2 text appeared after the harness pressed `F3`. This is expected.
- No flicker, black frames, broken shaders or soft-locks.

## Bug Repro Packs

### 1. Top-left room name label draws over level geometry — Minor
- **Build / Commit / Seed:** `3.6 THE ROSE-GLASS CRUCIBLE` | Seed not shown
- **Steps to Reproduce:**
  1. Start a run and go right into `ROOT CROSSING`.
  2. Look at the room label under the HP pips.
- **Expected vs. Actual:**
  - Expected: the label sits on a backing panel or a clear area, like the bottom-right form panel.
  - Actual: the light platform bar runs through `ROOT CROSSING`, so the label is harder to read (00:51, 00:57).
- **Evidence:** `2026/12/27/14:23-hollow.mp4` (00:51–00:57), `/workspace/vein-qa/2026-12-27-1410/hollow-vein/f_51.png`, `f_57.png`

## Not Verified
- **Bottom-right HUD panel hiding the player** (Minor from 12:27): `videoReview` reports it again at 00:51 in `ROOT CROSSING`. The extracted frame at 00:51 doesn't clearly show the player under the panel, so this is not confirmed as still open.
- **Shrine loadout:** an `ENTER · LOADOUT` prompt appears at the `DASH CHASM` shrine (01:00, 03:30, 07:21). The harness's `Enter` check at 00:29 ran after the player had already left `MOSS SHRINE`, so the modal was never opened.

## Notes
- Recording started 14:23 EST; ~8.0 min of real gameplay. No rerun needed.
- No source files were modified.
