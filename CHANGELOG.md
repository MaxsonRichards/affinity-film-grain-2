# Changelog

## 3.0.0

A complete rewrite of MR Film Grain with a new procedural synthesis engine and a redesigned editing workflow.

- Nine distinct grain algorithms, including photographic emulsion, silver halide, blue noise, fractal, cellular, Gabor and sparse particle synthesis.
- Two independently configurable engines with variance-balanced mixing.
- Independent scale, density, size variation, clustering, irregularity, softness and algorithm-specific controls.
- Contrast up to 300%, independent chroma scale, polarity and five-point tonal response.
- Sixteen built-in configurations, including Fine 65mm, Classic 35mm, Coarse 16mm, Gradient Dither and Distressed.
- Native-resolution 16-bit synthesis, adapted to RGB/8 and RGB/16 documents.
- Consistent default pixel scaling across artboards, with optional canvas-relative scaling.
- Native pixel layers on artboards, with in-place bitmap updates and saved layer settings.
- Live/deferred texture preview, preset recognition and reset to defaults.
- Memory-budgeted caches, reusable rendering buffers and raster validation safeguards.

**Installation:** Import `MRFilmGrain3.0.afscripts` using Affinity's Scripts Library. The JavaScript source is available separately.

Requires Affinity 3.3+ with scripting enabled. Version 2.0 grain layers are not automatically migrated.

## 2.0.1 and earlier

See the [previous releases](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1).
