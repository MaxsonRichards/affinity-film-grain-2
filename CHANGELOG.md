# Changelog

## 3.0.0

Version 3 rebuilds how the script generates grain and how you edit it in Affinity.

- Pick from nine algorithms, including photographic emulsion, silver halide, blue noise, Gabor, and sparse particle grain. The two grain engines have their own algorithm, scale, seed, and shape settings. The mix controls the secondary engine's share of the combined variance.
- Adjust the grain's contrast up to 300% independently of layer opacity. Set the chroma scale and polarity, and tune the grain separately in blacks, shadows, midtones, highlights, and whites.
- Start from one of 16 presets. The Style menu recognizes matching settings, switches to Custom as you edit, and lets you return to the defaults.
- Grain is generated at native pixel resolution with 16-bit precision internally, then adapted for RGB/8 or RGB/16. Scale is fixed in pixels by default. Turn on **Scale relative to canvas** if you want the grain to grow with the canvas or artboard.
- Artboards get their own pixel layers and saved settings. The script updates the bitmap in place when it can reuse the existing layer.
- Turn off **Live texture preview** to defer rendering while you make changes. The renderer reuses buffers, caps cache memory, and checks raster sizes before allocating them.

To install, import `MRFilmGrain3.0.afscripts` through Affinity's Scripts Library. You'll need Affinity 3.3 or later with scripting enabled. You can also use the [JavaScript source](MRFilmGrain.js).

If you're upgrading from 2.0, hide or remove the old grain layer and run 3.0 to create a new one.

## 2.0.1 and earlier

See the [previous releases](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1).
