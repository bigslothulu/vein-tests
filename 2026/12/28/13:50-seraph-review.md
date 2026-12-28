# Seraph Vein v11.7.0 — Uncapped-FPS Playtest Review (2026-12-28 13:50 EST)

**Status:** PASS
**Bugs Found:** 0 Critical / 0 Major / 0 Minor (0 Needs Design Review)
**Performance:** 90 FPS and 120 FPS targets met (645.76 FPS avg, 99.97% of frames ≤8.33 ms).
**Fix verification:** NDR-2 FIXED · NDR-3 FIXED · NDR-4 FIXED · NDR-1 dark-red plate stays gone.

## Build & Run Metadata
- **URL:** `https://seraph-vein.apps.grok.bot`
- **Build:** Title screen reads `V11.7.0 THE QUILL OF SERAPHIM` (`verify/title.png`). WASM ETag `W/"29423e20edc0aed976616f242c56fcc7"`, JS ETag `W/"d4bfb5fb5c5f8567e77530071d64408c"`, document ETag `W/"c7b0e58ff8bcde6711b66f009d5540f8"` (document last-modified Mon, 28 Dec 2026 18:48:31 GMT = 1:48 PM EST; assets last-modified 18:50:05 GMT = 1:50 PM EST). Both asset ETags differ from v11.6.0 (WASM `1f9916d0…`, JS `f78dd3b2…`). Reported commit `1945178ee08b7e0ad9106787b78eb7256283d9e1` is not exposed by the live build.
- **Seed:** `VEIN51A7` (debug state)
- **Recording Start (ET):** 2026-12-28 13:50:16 EST (`13:50`)
- **Active Gameplay Duration:** 480.91 s (~8.02 min; MP4 491.32 s, 960×540, 12,283 frames, 13,434,503 bytes)
- **Harness:** Headless Chromium 960×540, SwiftShader WebGL + `--disable-frame-rate-limit --disable-gpu-vsync`. Host load average before start: 0.24, 0.32, 1.25. Output directory `/workspace/vein-qa/2026-12-28-1350/seraph-vein/`.
- **Console / Page / Network / WebGL Errors:** 0 / 0 / 0 / 0 context losses (1 expected warning: `No available adapters.`; 1 info: `GPU ready backend=Gl present=AutoNoVsync`)

## Uncapped FPS & Frame-Time Telemetry (active gameplay, 310,556 rAF frames)
- `avgFps`: **645.76** (`avgFrameMs`: **1.55 ms**)
- `p50`: **1.4 ms** · `p95`: **3.4 ms** · `p99`: **5.0 ms** · `max`: **15.2 ms** · `p1LowFps`: **200**
- **90 FPS budget (`≤11.11 ms`):** **99.994%** of frames (18 frames above)
- **120 FPS budget (`≤8.33 ms`):** **99.968%** of frames (99 frames above)
- **60 FPS budget (`≤16.67 ms`):** **100%** of frames (0 frames above)
- **Stalls:** **0 >100 ms**, **0 >250 ms**
- Compared with v11.6.0 at 13:11 (727.27 FPS, 1.38 ms). Slightly lower, still far above both targets.

## Gameplay Coverage
- Title menu clean. Gameplay confirmed at ~00:09 (`NAVE GATE`, HP 6/6).
- **Rooms (3 unique, 19 transitions):** `NAVE GATE`, `DROWNED CLOISTER`, `SUNKEN SANCTUM`.
- **Stances:** `VESPER BLADE`, `CHOIR HALBERD`, `PRISM TWIN-FANGS` (Q cycled all three; debug polls: 96 / 83 / 67).
- **Combat:** `SERAPH STRIKE` triggered in all three stances.
- **Boss:** `VESPER-PUPPET OF THE CHOIR` engaged in `SUNKEN SANCTUM` on four visits (~01:05, ~03:33, ~05:11, plus the first). Debug boss HP went 46 → 44 (~05:45), so the boss took damage. White and yellow windup rings were visible around the boss.
- **Deaths:** 5, each showing the `FALLEN / PRESS JUMP TO RISE` screen, with respawn at 6/6 HP in `NAVE GATE` (~01:57, ~02:49, ~04:25, ~06:01, ~07:51). The harness recovered the two deaths it detected (04:24.7 and 06:00.2) with `R`. The other three recovered between death checks via scripted inputs. Debug `deaths` stayed 0 on every poll even though five FALLEN screens and respawns occurred; on v11.6.0 this counter reached 5. Debug-only, not player-facing.
- **Menus:** Tab map (~00:35, VEIN MAP, completion 1%), Escape while map open returned to play, Escape pause (~00:39), Tab while paused stayed on pause, late M map (~07:25, completion 4%) and Escape pause (~07:29) opened and closed cleanly.

## NDR-2 Check — gothic arches and diagonal light shafts
**FIXED.** Full frames of `NAVE GATE` (`00:20`, `verify/ndr2_nave_gate_20.png`), `DROWNED CLOISTER` (`00:56`, `verify/ndr2_drowned_cloister_56.png`), and `SUNKEN SANCTUM` (`01:06`, `verify/ndr2_ndr4_sunken_sanctum_66.png`) show gothic pointed arches on the background pillars and pale diagonal light shafts crossing them. Foreground platforms, player, enemies, and HUD remain readable.

## NDR-3 Check — Prism Twin-Fangs cross-slash
**FIXED.** `PRISM TWIN-FANGS` `SERAPH STRIKE` draws a cyan-and-pink/violet dual cross-slash (`X`) with small spark pixels at the slash tips. Confirmed on full frames at `01:37.4` (`SUNKEN SANCTUM`, `verify/ndr3_prism_x_97.4.png`), `02:30.1` (`DROWNED CLOISTER`, `verify/ndr3_prism_x_150.1.png`), and `05:14.0` (`SUNKEN SANCTUM`, `verify/ndr3_prism_x_314.0.png`). No gray concentric rings seen in the sampled Prism attack windows.

## NDR-4 Check — boss nameplate position
**FIXED.** `VESPER-PUPPET OF THE CHOIR` name and HP bar are in a top-center HUD strip, clear of the top-left HUD and of the player sprite (`01:06` `verify/ndr2_ndr4_sunken_sanctum_66.png`, `01:10` `verify/ndr4_boss_hud_70.png`). No bottom-center nameplate remains.

## NDR-1 Check — flat translucent dark-red rectangle
**Still gone.** `VESPER BLADE` shows a silver-white crescent (`00:46.8`, `verify/vesper_strike_46.8.png`); `CHOIR HALBERD` shows a golden-orange crescent cleave (`01:03.2`, `verify/choir_strike_63.2.png`); Prism shows the cyan/violet X. No flat dark-red plate on inspected full frames.

## Other observations
- **Telegraphs:** boss windup rings appeared white (`01:10`) and yellow (`03:41`, `05:14`). An amber-crimson heavy-hazard telegraph was not distinctly isolated in sampled frames.
- **Hit-stop (25–45 ms):** not measurable from the 25 fps recording; no visual hitch or stall was logged (max frame 15.2 ms).

## Issues
None confirmed.
