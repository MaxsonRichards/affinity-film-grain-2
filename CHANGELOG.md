# Changelog

## 3.0.2

- Added **Hybrid Emulsion**, a 50/50 blend of Photographic Emulsion and Gaussian grain at 50% Amount. The preset uses monochrome grain with a flat tonal response.

## 3.0.1

- Fixed the Secondary Mix slider closing when crossing 0%. The primary and secondary controls stay visible and are disabled when their engine contributes 0%. Changing the grain type still updates which controls are shown.

## 3.0.0

- Added nine grain algorithms and two engines with independent algorithm, scale, seed, and shape settings. **Secondary mix** sets each engine's share of the combined variance.
- Added contrast up to 300%, independent chroma scale, polarity, and five-point tonal response.
- Added 16 presets, automatic preset recognition, and a reset to defaults.
- Grain is generated at native resolution with 16-bit precision internally and adapted for RGB/8 or RGB/16. Scale is fixed in pixels by default, with optional canvas-relative scaling.
- Artboards have their own native pixel layers and saved settings. Existing artboard bitmaps can update in place.
- Added the option to defer texture generation by disabling **Live texture preview**. The renderer reuses buffers, limits cache memory, and validates raster sizes before allocation.

Requires Affinity 3.3 or later with scripting enabled. Import `MRFilmGrain3.0.afscripts` through Scripts Library or run the [JavaScript source](MRFilmGrain.js). To replace a 2.0 effect, hide or remove its layer and apply 3.0 as a new layer.

## 2.0.1 and earlier

See the [previous releases](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1).
