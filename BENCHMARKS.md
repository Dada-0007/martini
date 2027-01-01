# Martini benchmarks

Numbers only: measured in game from Martini's own log, with no estimates. Anyone can reproduce them and add theirs.

## Measured results

| Version | GPU (VRAM) | RAM | Output | Upscaler | Frame gen | Real FPS | Shown FPS | Card memory | Errors |
|---|---|---|---|---|---|---|---|---|---|
| 8.0.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS (up to 3 per frame) | 30.3–34.6 | about 130 | 5.4–6.6 of 6.9 GB budget | 0 |
| 7.6.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 1920x1080 | DLSS Quality | DLSS (up to 3 per frame) | 28.5–30.0 | 112–120 | 6.1–6.3 of 6.8 GB budget | 0 |
| 7.6.0 | RTX 5060 (8 GB) | 32 GB DDR4-3200 | 3840x2160 | DLSS Quality | DLSS (up to 3 per frame) | 10–20 | — | 7.4–7.9 of 6.5 GB budget (over) | 0 |

**8.0.0 row:** standing still at nine places for 12 seconds each, full textures, DLSS 5 at 100%, light and shadows High to Ultra. Driving is not measured yet.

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
