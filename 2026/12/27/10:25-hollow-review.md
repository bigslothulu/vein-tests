# Hollow Vein — QA Playtest Review (2026-12-27 10:25 EST)

**Status:** PASS — 0 Critical, 0 Major, 3 Minor (1 Needs Design Review)
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.4 CATHEDRAL OF SHARP INK` (**new build** since `3.3`; HTML Last-Modified Dec 27, 2026 09:34 EST, ETag `0e32642a…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 549.0s scripted loop / 560.6s recording)
**Video:** `2026/12/27/10:25-hollow.mp4` (10.5 MB, 14,016 frames, 25 fps, 960×540, 560.64s)
**Note:** this fire started 5 minutes late.

## Perf & Stability
- **FPS:** avg **55.69** | min 2.07 | p5 30.03 | median 59.88
- **Stalls (>250ms):** 1 (startup, 483ms)
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 278 polls. Modes: `title`, `play`, `pause`, `dead`. Rooms (8): `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `DASH CHASM`, `LANTERN WELL`, `MOSS RELIQUARY`, `MOLTEN SPAN` (30 transitions). Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. 167 explore steps. **Deaths: 1** (down from 8 at 08:20 EST).

## Verified Fixes Since `3.3`
- **Early `MOSS SHRINE` death:** the same three 1.5s `ArrowRight` holds from spawn now leave HP at 5/5 (previously 5→2 and death at 00:28).
- **Art:** the new sharp-ink look renders crisply; no blur, flicker, black frames or z-fighting.

## Visual & Gameplay Verification (`videoReview` + extracted frames)
- Title `3.4 CATHEDRAL OF SHARP INK` (`title.png`); `Enter` → `play` at 00:06–00:10. The camera keeps the player in view, including tether swings in `LANTERN WELL` (03:42, 07:00).
- `F3` overlay at 00:29 (in-game ~34–49 FPS). `PAUSED` (08:31) defaults to `RESUME`; `CARTOGRAPHER'S PARCHMENT` (08:35, `mid4.png`) is legible. Both now leave the scene undimmed behind them (the death screen still dims) — flagged for awareness.
- The only death: dropped onto floor spikes in `MOLTEN SPAN` at 08:55; `R` respawn worked at 09:02.
- Unconfirmed (videoReview only): a large white rectangular smear across the bottom-middle of the screen during a dash at 07:34.

## Bug Repro Packs

### 1. NPC dialogue lines stack on top of each other and become unreadable — Minor
- **Build / Commit / Seed:** `3.4 CATHEDRAL OF SHARP INK` | Seed not shown
- **Steps to Reproduce:**
  1. Start a run and walk right through `MOSS SHRINE` past the `HOLLOW PILGRIM` and `BLIND BELL-FOUNDER` NPCs.
  2. Stand where both NPCs' talk ranges overlap (~02:42).
- **Expected vs. Actual:** Expected one readable line at a time. Actual: both NPCs' lines (`…0 BOSS CLEARS. I CAST BY EAR.` and `CLEAR THE FOUR. AND THE SANCTUARY UNLOCKS THE CHOIR.`) draw at the same height on top of each other, and their name tags overlap too (02:42, 05:48, 07:34, 08:04). The text also draws over the player and platforms (00:23, 02:41, 02:54).
- **Evidence:** `2026/12/27/10:25-hollow.mp4` (02:42, 07:34), `/workspace/vein-qa/2026-12-27-1010/hollow-vein/f_162.png`, `f_454.png`

### 2. Bottom-right form/hint HUD overlaps level geometry — Minor
- **Build / Commit / Seed:** `3.4 CATHEDRAL OF SHARP INK` | Seed not shown
- **Steps to Reproduce:**
  1. Play into `LANTERN WELL` or `ROOT CROSSING`.
  2. Look at the bottom-right `CENSER GREATBLADE / E THREAD · Q FORM · M MAP` text.
- **Expected vs. Actual:** Expected the HUD on a clear backing or in a free area. Actual: the text now sits at the bottom right with no backing and lands right on the white floor and platform lines, which hurts readability (00:46, 01:00, 02:34, 03:47–04:19; `end.png` at 09:16 in `ROOT CROSSING`).
- **Evidence:** `/workspace/vein-qa/2026-12-27-1010/hollow-vein/end.png`, `midX.png`, `f_511.png`

### 3. `Enter` at the shrine does not open `SHRINE LOADOUT` — Minor (Needs Design Review)
- **Build / Commit / Seed:** `3.4 CATHEDRAL OF SHARP INK` | Seed not shown
- **Steps to Reproduce:**
  1. Stand at the `MOSS SHRINE` shrine until the `ENTER LOADOUT` prompt shows.
  2. Press `Enter`.
- **Expected vs. Actual:** Expected the `SHRINE LOADOUT` modal. Actual: the debug modal stays `none` (00:27). At 06:46 and 09:02 the prompt was showing, but `Enter` started floating NPC dialogue instead of opening the loadout. The player can still walk away, so nothing soft-locks. The loadout may now need an unlock first or another key, so this needs a design call.
- **Evidence:** `2026/12/27/10:25-hollow.mp4` (00:27, 06:46, 09:02), `/workspace/vein-qa/2026-12-27-1010/hollow-run.out` (`shrine-enter-check`)

## Notes
- Recording started 10:25 EST; ~9.2 minutes of real gameplay (00:10–09:19). No source files were modified.
