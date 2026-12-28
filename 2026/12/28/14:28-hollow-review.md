# Hollow Vein — Uncapped-FPS Playtest Review (2026-12-28 14:28 EST)

**Status:** FAIL
**Bugs Found:** 1 Critical / 0 Major / 2 Minor
**Performance:** 90 FPS target met on average (111.41 FPS). 120 FPS target not met (37.30% of frames ≤8.33 ms).

## Build & Run Metadata
- **URL:** `https://hollow-vein.apps.grok.bot`
- **Build:** **NEW** `3.6.7 THE ROSE-GLASS CRUCIBLE`. WASM ETag `49804268…`, JS ETag `c872a767…` (was 3.6.6 `c2fa793f…` / `4b2307c2…`)
- **Seed:** none exposed
- **Recording Start (ET):** 2026-12-28 14:28 EST
- **Active Gameplay Duration:** 481.8 s (~8.0 min; MP4 493.7 s, 960×540, 12,342 frames, **3.5 MB**, down from about 13 MB on 3.6.6 because most art is missing)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. The box was idle at the start (load average 0.65).
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (no warnings)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 53,675 rAF frames)
- `avgFps`: **111.41** (`avgFrameMs`: **8.98 ms**). 3.6.6 at 12:25 ran at 134.34.
- `p50`: **8.8 ms** · `p95`: **11.8 ms** · `p99`: **14.0 ms** · `max`: **34.5 ms** · `p1LowFps`: 71.43
- **90 FPS budget (`≤11.11 ms`):** **91.60%** of frames
- **120 FPS budget (`≤8.33 ms`):** **37.30%** of frames
- `≤16.67 ms` (60 FPS): 99.78%
- **Stalls:** **0 >100 ms**, **0 >250 ms**. The 30-second windows ranged from 96 to 127 FPS.
- Note: this build draws much less on screen (see BUG-1) and still runs slower than 3.6.6.

## Gameplay Coverage
- The title showed `3.6.7`. Enter started the game, and gameplay was confirmed at about `00:11` (`MOSS SHRINE`, HP 5/5).
- **Rooms (8 unique, 33 transitions):** `MOSS SHRINE`, `SPORE GALLERY`, `ROOT CROSSING`, `LANTERN WELL`, `CISTERN OF THE DROWNED CHOIR`, `MOSS RELIQUARY`, `MOLTEN SPAN`, `DASH CHASM`.
- **Forms:** `VEIN NEEDLE`, `CENSER GREATBLADE`. **Deaths:** 6, and `R` respawned the player every time. Pause (`07:29`) and Map (`07:33`) opened and closed cleanly.
- Game logic works: the debug state shows movement, HP loss, deaths, room transitions, and form swaps.

## Issues

### BUG-1 — Player, enemies, NPCs, shrine rings, and props are not rendered (only flat level rectangles and HUD draw)
1. **Summary & Severity:** **Critical**. A new regression in 3.6.7. Players can't see their character or threats, so the game is not playable visually.
2. **Build / Commit / Seed:** 3.6.7, WASM `49804268…` / JS `c872a767…` / no seed
3. **Steps to reproduce:**
   1. Open `https://hollow-vein.apps.grok.bot` (960×540).
   2. Press Enter on `DESCEND`.
   3. Move with A/D and attack with J in `MOSS SHRINE` and `SPORE GALLERY`.
4. **Expected vs. Actual:** On 3.6.6 (12:25 run), the player sprite, enemies, the shrine ring and `ENTER LOADOUT` marker, obelisks, and orbs were all visible. On 3.6.7, every sampled frame shows only flat slate rectangles for the level geometry, plus the HUD, banners, and labels. There is no player, no enemies, and no shrine art. Some props draw as large flat rectangles. For example, a solid beige block covers the top of `LANTERN WELL` (`07:47–08:07`), and pale-cyan slabs fill `MOSS RELIQUARY` (`01:38`). No console or WebGL errors were logged.
5. **Evidence:** `playtest.mp4` throughout, especially `00:27`, `01:38`, `04:47`, and `08:00`. Frames are in `verify/hollow_tile.png` and `verify/chk.png`. Compare with `2026-12-28-1210/verify/h_26.png` (3.6.6).

### BUG-2 — F3 performance overlay no longer appears
1. **Summary & Severity:** Minor.
2. **Build:** 3.6.7 (same as above)
3. **Steps to reproduce:**
   1. Start a game.
   2. Press F3 in `MOSS SHRINE`.
4. **Expected vs. Actual:** On 3.6.6, the FPS/ms overlay showed at `00:28–00:30`. On 3.6.7, no overlay appears after F3 (frame at `00:30.5`).
5. **Evidence:** `verify/chk.png` (top-right tile). F3 was pressed at about `00:30`.

### BUG-3 — Bottom-right form box text spills over the box border
1. **Summary & Severity:** Minor.
2. **Build:** 3.6.7
3. **Steps to reproduce:**
   1. Start a game.
   2. Look at the form box in the bottom-right corner.
4. **Expected vs. Actual:** I expected the form name to sit inside its box, as on 3.6.6. Instead, a new second line (`E THREAD · Q FORM · M MAP`) is drawn on the box's bottom border and clips through it, in every room.
5. **Evidence:** `verify/hollow_tile.png` (all four tiles, bottom-right).

### Not counted
- The video model claimed room banners overlap the HP pips. Frames at `00:27` show the room label below the pips, readable, so this is not an overlap.
- `LORE OBELIS<` (`01:38`) is the pixel font's K glyph.
- The claimed skipped death screen at `07:04` matches the known harness timing artifact (`R` is pressed as soon as a death is detected). It was withdrawn at 12:25.
