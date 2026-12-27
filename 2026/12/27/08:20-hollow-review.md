# Hollow Vein — QA Playtest Review (2026-12-27 08:20 EST)

**Status:** PASS — 0 Critical, 0 Major, 1 Minor (Needs Design Review)
**Target:** https://hollow-vein.apps.grok.bot
**Build / Commit / Seed:** `3.3 ECHOES OF THE CRYPT` (**new build** since `3.2`; HTML Last-Modified Dec 27, 2026 07:52 EST, ETag `d6a4eb7b…`) | Seed: not shown on screen
**Harness:** Playwright + SwiftShader (`960×540`, DPR 1, 546.2s scripted loop / 557.1s recording)
**Video:** `2026/12/27/08:20-hollow.mp4` (5.4 MB, 13,927 frames, 25 fps, 960×540, 557.08s)

## Perf & Stability
- **FPS:** avg **55.99** | min 2.22 | p5 30.03 | median 59.88
- **Stalls (>250ms):** 2 (startup only, at ~1.1s and ~1.5s; max 450ms)
- **Console Errors:** 0 | **Page Errors:** 0 | **Failed/4xx+ Requests:** 0 | **WebGL Context Lost:** 0
- **Console:** warning `No available adapters.` (SwiftShader fallback); info `wgpu adapter: ANGLE (… SwiftShader driver) (WebGL2)`
- **Debug Global:** `window.__GAME_DEBUG__` exposed; 277 polls. Modes: `title`, `play`, `dead`, `pause`. Rooms (8): `MOSS SHRINE`, `LANTERN WELL`, `SPORE GALLERY`, `MOSS RELIQUARY`, `MOLTEN SPAN`, `ROOT CROSSING`, `DASH CHASM`, `CHAIN FOUNDRY` (36 transitions). Forms: `VEIN NEEDLE`, `CENSER GREATBLADE`. 160 explore steps, 15 direction flips. Deaths: 8 (down from 15 in the 3.2 run), all respawned cleanly with `R`.

## Visual & Gameplay Verification (`videoReview` + extracted frames + screenshots)
- **Start:** Title `HOLLOW VEIN / 3.3 ECHOES OF THE CRYPT` with `DESCEND` highlighted (`title.png`); `Enter` started play in `MOSS SHRINE` at 00:09 (debug `mode=play` within 10s).
- Clean WebGL2 rendering; no flicker, black frames, z-fighting, soft-locks or frozen segments. Camera keeps the player on-screen through all transitions (e.g. 00:46, 01:09, 05:39).
- **Overlays:** death screen `THE VEIL CLOSES / R TO RISE AGAIN` (00:28, 04:14) dims correctly; `PAUSED` (08:32) defaults to `RESUME`; `CARTOGRAPHER'S PARCHMENT` map (08:36, `mid4.png`) is legible, apostrophe renders, top-right hint hidden while open, and all rooms connect. `F3` perf overlay toggles cleanly (00:32–00:35). All 9 overlay checks ended in `play`.
- **Form switch:** `Q` shows a centered banner plus the top-right form label (00:48, `f_0048.png`); both legible, no overlap in extracted frames.
- **New rooms seen this build:** `MOSS RELIQUARY` (01:33), `DASH CHASM` (05:49).
- **Verified fix:** The bitmap `S` glyph renders cleanly without the `$`-like vertical bar (`MOSS SHRINE`, `THE VEIL CLOSES`, 00:28).
- Shrine check: `Enter` at the shrine at 00:27 did not open `SHRINE LOADOUT` because the player was already dying (HP 2→0); loadout not exercised this run.

## Bug Repro Packs

### 1. Fast early death in `MOSS SHRINE` beside a cyan block with no visible enemy — Minor (Needs Design Review)
- **Build / Commit / Seed:** `3.3 ECHOES OF THE CRYPT` | Seed not shown
- **Steps to Reproduce:**
  1. Load `https://hollow-vein.apps.grok.bot` at `960×540`, press `Enter` on `DESCEND`.
  2. Hold `ArrowRight` for 1.5s three times in a row from the spawn point in `MOSS SHRINE`.
- **Expected vs. Actual:** Expected the starting room to give the player a little room to learn, or to make nearby hazards obvious. Actual: the player stopped at `x` 887 beside a cyan block, and HP dropped 5→4→2→0 within about 6s. The player died around 00:28, under 20s after starting, with no mobile enemy visible. The player sprite overlaps the cyan block at 00:26–00:28; the exact damage source wasn't confirmed. Later deaths had clear causes (orange lava floor at 04:11, spinning gears at 07:18). May be intended difficulty; needs a design call on hazard readability near the spawn.
- **Evidence:** `2026/12/27/08:20-hollow.mp4` (00:09–00:28, 04:11, 07:18), `/workspace/vein-qa/2026-12-27-0810/hollow-vein/damage-0026.png`, `/workspace/vein-qa/2026-12-27-0810/hollow-vein/f_0028.png`

## Notes
- Recording started 08:20 EST; ~9.1 minutes of real gameplay (00:09–09:16).
- No source files were modified.
