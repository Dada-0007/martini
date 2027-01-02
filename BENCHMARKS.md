# Martini benchmarks

Numbers only: measured in game from Martini's own log, with no estimates. Anyone can reproduce them and add theirs.

## Measured results

| Version | GPU (VRAM) | RAM | Output | Upscaler | Frame gen | Real FPS | Shown FPS | Card memory | Errors |
|---|---|---|---|---|---|---|---|---|---|
| 8.2.0 standing, a street by day | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | off | 39–41 | 39–41 | 5.2–5.4 of 6.9 GB budget | 0 |
| 8.2.0 standing, a street at night | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | off | 42 | 42 | 5.4–5.5 of 6.9 GB budget | 0 |
| 8.2.0 standing | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS 4x | 32 | about 128 | 5.7 of 6.9 GB budget | 0 |
| 8.1.0 standing | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS Dynamic | 34 | about 150 | 5.5–6.1 of 6.8 GB budget | 0 |
| 8.1.0 standing | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 2560x1440 | DLSS Performance, DLSS 5 at 75% | off | 37 | 37 | 5.8–6.0 of 6.6 GB budget | 0 |
| 8.1.0 standing, mods off | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | off | 37–38 | 37–38 | 5.5–6.0 of 6.8 GB budget | 0 |
| 8.1.0 standing, mods off, DLSS 5 off | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | off | 47–48 | 47–48 | 5.5–6.0 of 6.8 GB budget | 0 |
| 8.1.0 chase | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS 4x | 28–30 day, 26 night | 105–120 | 5.9–6.2 of 6.8 GB budget | 0 |
| 8.0.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS (up to 3 per frame) | 30.3–34.6 | about 130 | 5.4–6.6 of 6.9 GB budget | 0 |
| 7.6.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS (up to 3 per frame) | 28.5–30.0 | 112–120 | 6.1–6.3 of 6.8 GB budget | 0 |
| 7.6.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 3840x2160 | DLSS Quality | DLSS (up to 3 per frame) | 10–20 | — | 7.4–7.9 of 6.5 GB budget (over) | 0 |

**8.0.0 row:** standing still at nine places for 12 seconds each, full textures, DLSS 5 at 100%, light and shadows High to Ultra. Driving is not measured yet.

**8.2.0 rows:** the same settings, DLSS 5 at 100%, full textures, Martini World and about thirty mods on. Seven runs of the day street, one at night, and nine minutes with 4x. The same two streets gave 36 and 40 in 8.1.0 that morning, with seven mods. Five of six runs in a row had at most one short pause in 40 seconds, and one had eleven with the same settings. Chases are not measured yet.

**8.1.0 rows:** the same settings as 8.0.0, and full textures. *Standing* is a busy street, 35 seconds for each kind of made frames, with the game's window in front. *Chase* is a car at speed with five stars for six minutes, four by day and two at night; no memory left the card in all of it. At 1440p with DLSS 5 at 100% the same street gives 25: keep it at 75% there.

**Made frames, counted on the same street (RTX 5060, 144 Hz screen):**

| Setting | Pictures for each real one | Real FPS | Shown FPS |
|---|---|---|---|
| Off | 1 | 42–45 | 42–45 |
| 4x | 4.00 | 32 | 128 |
| 5x | 5.00 | 30 | 150 |
| 6x | 6.00 | 31 | 185 |
| **Dynamic** | 4.0–5.0 | **34** | **150** |

**What the 4K row shows:** on an 8 GB card, a 4K output overfills the card. Use 1080p or 1440p for steady frames.

**Known after loading (7.6.0):** short freezes of up to about 0.5 s at 1080p while the world's textures arrive. They now happen while the picture is still dark.

## Add your result

1. Play for at least 5 minutes in the open world.
2. On Home, press **Copy my card + FPS**.
3. Paste it in the [Martini wall (issue #1)](https://github.com/Dada-0007/martini/issues/1) with a screenshot.
4. If you can, attach `logs/launcher.log` from the Martini folder.

Results with a screenshot and a log go into the table above.

## How the numbers are read

- **Real FPS:** frames the game itself renders (`render::frames: N fps`).
- **Shown FPS:** frames including the generated ones (`N fps with generated ones`).
- **Card memory:** `N of M MiB on the card`. When N is over M, expect stutter.
