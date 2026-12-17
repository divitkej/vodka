# VODKA for 4 GB laptops (experimental)

This is a modified version of [VODKA](https://github.com/skuza-oss/vodka) by skuza and its contributors, itself a fork of [larp](https://github.com/larpcity/larp). It was changed between 15 and 17 December 2026, starting from VODKA commit `bd9b7c2` (14 December 2026, 0.7.3). It is not an official VODKA release, so please do not report problems with it to the VODKA project. The licence is the same: GPL-3.0-or-later, see [LICENSE](../LICENSE).

It was tuned on one PC only: RTX 3050 Laptop 4 GB, i5-11400H, 16 GB RAM, Windows 11. It contains source code only. There is no ready-made exe, and no game files, saves or NVIDIA files.

## Known problems

- **It can crash.** On 17 December a normal play session ended in an access violation in NVIDIA's `nvwgf2umx.dll`, reached through the frame generation present path, about 2.5 minutes after starting. System memory was 96% used. The cause is not known.
- The game's Saved Games screen once stayed blank. The cause is not known. Esc returned to the game.
- Ground can stay dark or smooth for some seconds after entering an area.
- Back up your saves before trying it.

## What to expect

About 16 to 22 FPS before frame generation in the story scenes measured, at 1280x720 output. Most measurements are single runs. Driving in the open world has not been measured yet.

## Settings used

The new switches are environment variables and are off by default.

| Variable | Value | What it does |
| --- | --- | --- |
| `VODKA_POOL_MB` | `2000` | Caps the game's streaming pool |
| `VODKA_POOL_STRETCH_MB` | `200` | Lets the pool rise this far for a few seconds while loads are refused |
| `VODKA_POOL_BURST_S` | `8` (default) | How long such a rise lasts |
| `VODKA_POOL_REST_S` | `8` | Shortest rest between two rises |
| `VODKA_UPLOADED_HOST` | `1` | Keeps some GPU-read buffers in system memory |
| `VODKA_TIGHT` | `1` | Packs small card copies closer together |
| `VODKA_RT_REFIT_EVERY` | `3` | Updates ray tracing shapes on one request in three |

Existing VODKA switches used with them: `LARP_DSTORAGE_WORKERS=6`, `LARP_SUBRENDER_WORKERS=6`, `LARP_CARD_HEAP_MB=32`, `LARP_RESOLUTION=1280x720`, `LARP_RT=hardware`, and `--card-budget 3800` on the command line.

In `settings.ini`: `neural_rendering = off`, `ray_reconstruction = off`, `frame_generation = 2x`, `upscaler_mode = ultra performance`, `crowd_density = 100%`, `traffic_density = 50%`.

## Other switches in the code

- Tried, no gain or not in use: `VODKA_TILES_ON_COPY`, `VODKA_TILE_HEAP_MB`, `VODKA_RT_POS_EVERY`, `VODKA_TARGETS_HIGH`, `VODKA_UI_PLANE`.
- Extra log output only: `VODKA_COPIES_LIST`, `VODKA_MEM_LIST`, and shader names with `LARP_CARD_TIMES=1`.

The unit tests were not run on the latest version of these changes.
