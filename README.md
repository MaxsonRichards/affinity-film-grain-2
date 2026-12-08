# MR Film Grain 3.0

MR Film Grain is a free, open-source film grain script for Affinity 3.3+. It includes 17 presets and nine grain algorithms that can run in either of two independently configurable engines. The script applies grain to a separate pixel layer and stores the settings on that layer for later editing.

**[Download MR Film Grain 3.0.2 (.afscripts)](https://github.com/MaxsonRichards/mr-film-grain/releases/download/v3.0.2/MRFilmGrain3.0.2.afscripts)**

[Before & after](#before--after) · [Controls](#controls) · [JavaScript source](MRFilmGrain.js) · [Changelog](CHANGELOG.md)

## Installation

Requires **Affinity 3.3 or later** with scripting enabled. Supported document formats are **RGB/8** and **RGB/16**.

1. Download [MRFilmGrain3.0.2.afscripts](https://github.com/MaxsonRichards/mr-film-grain/releases/download/v3.0.2/MRFilmGrain3.0.2.afscripts).
2. In Affinity, open **Scripts Library** and choose **Import Scripts…** from the panel menu.
3. Select the downloaded file. On first run, choose **Trust & Run** if prompted.

The [JavaScript source](MRFilmGrain.js) can also be run in Affinity's script editor or installed with [Affinity Script Manager](https://github.com/JiriKrblich/Affinity-script-manager).

## Usage

Run **MR Film Grain 3.0.2**, select a preset under **Style** or configure the two grain engines, then click **OK**. The script creates a pixel layer named **MR Film Grain 3** in **Linear Light** blend mode.

To edit an existing effect, run the script again on the same canvas or artboard. Keep the grain layer at the top level of its canvas or artboard so the script can locate it. In a document with multiple artboards, select the artboard or one of its layers before running the script. Each artboard stores its own settings.

**Cancel** discards preview changes. **Undo** reverts an applied change. To replace a 2.0 effect, hide or remove its layer and apply 3.0 as a new layer.

[![MR Film Grain 3.0.2 dialog showing the grain engines, preset menu, strength and color, and tonal response controls](images/MRFilmGrain_Interface.png)](images/MRFilmGrain_Interface.png)

## Before & after

### Fine 65mm on a portrait

**Before**

[![Portrait before grain](images/Woman_Before.png)](images/Woman_Before.png)

**After**

[![Portrait with customized Fine 65mm grain](images/Woman_After_Fine65mm.png)](images/Woman_After_Fine65mm.png)

Photo by [Dishant Chudasama on Pexels](https://www.pexels.com/photo/abstract-nighttime-portrait-with-motion-blur-effect-40129515/).

### Coarse 16mm on a night photo

**Before**

[![Zell am See at night before grain](images/Lake_Before.png)](images/Lake_Before.png)

**After**

[![Zell am See at night with customized Coarse 16mm grain](images/Lake_After_Coarse16mm.png)](images/Lake_After_Coarse16mm.png)

Photo by [Martin Leitgeb on Pexels](https://www.pexels.com/photo/scenic-night-view-of-zell-am-see-lakeside-village-39407843/).

### Classic 35mm on geometric artwork

**Before**

[![Panels before grain](images/Panels_Before.png)](images/Panels_Before.png)

**After**

[![Panels with customized Classic 35mm grain](images/Panels_After_Classic35mm.png)](images/Panels_After_Classic35mm.png)

### Velvet on a gradient

**Before**

[![Gradient before grain](images/Gradient_Before.png)](images/Gradient_Before.png)

**After**

[![Gradient with customized Velvet grain](images/Gradient_After_Velvet.png)](images/Gradient_After_Velvet.png)

## Controls

### Grain structure

Each engine has its own algorithm, scale, and seed. **Secondary mix** controls how much of the combined variance comes from the secondary engine. At 0% only the primary engine contributes. At 100% only the secondary contributes.

| Control | Function |
| --- | --- |
| Scale | Sets grain size from 0.1 to 128. A scale of 1 approximates the grain size of Affinity's Add Noise filter. |
| Seed | Selects a reproducible grain pattern. |
| Density / coverage | Sets particle concentration or surface coverage. |
| Size variation | Sets the spread of particle sizes. |
| Clustering | Controls how strongly particles group together. |
| Irregularity | Varies the shape of particles or other grain structures. |
| Softness | Softens the grain structure. |

Additional controls depend on the algorithm. Gabor offers bandwidth and orientation, for example, while Fractal exposes octaves, persistence, and lacunarity. Particle-shape controls have less visible effect at subpixel scales.

### Strength and color

**Tonal response** controls the strength of the effect in blacks, shadows, midtones, highlights, and whites.

| Control | Function |
| --- | --- |
| Amount | Grain layer opacity, 0–100%. |
| Contrast | Contrast within the grain pattern, 0–300%. Independent of layer opacity. |
| Chroma | Luminance-aware color variation, 0–100%. |
| Chroma scale | Scale of the color variation, 25–300% of the grain scale. |
| Polarity | Bias toward darker or lighter grain, −100% to 100%. |
| Scale relative to canvas | Scales both engines using a 1440 × 1920 reference. Off by default, which keeps grain size consistent in pixels across canvases and artboards. |
| Live texture preview | Updates the texture as settings change. Disable it to defer rendering until you apply the effect or re-enable live preview. |

### Algorithms

| Algorithm | Grain structure |
| --- | --- |
| Photographic Emulsion | Multiscale grain inspired by film emulsion. |
| Silver Halide | Irregular particles inspired by silver-based emulsions. |
| Gaussian | Gaussian-distributed noise with adjustable spatial scale. |
| Uniform | Noise with a uniform value distribution. |
| Blue Noise | High-frequency texture with reduced low-frequency variation. |
| Fractal | Noise layered across several scales. |
| Cellular | Organic cellular patterns. |
| Gabor | Directional texture with adjustable bandwidth. |
| Sparse | Isolated particles or clusters. |

The photographic engines combine statistical synthesis and spatial filtering at fine scales with explicit particle generation at larger scales. Seeded sampling makes the result repeatable at the same settings and coordinates. Grain is generated at native resolution with 16-bit precision internally, then adapted for the document's bit depth.

## Presets

| Style | Character |
| --- | --- |
| Default | Balanced photographic grain. |
| Micrograin | Very fine, low-visibility texture. |
| Fine Emulsion | Subtle photographic grain. |
| Fine 65mm | Fine, dual-scale grain inspired by large-format film. |
| Classic 35mm | Medium-scale photographic grain. |
| Coarse 16mm | Pronounced, coarse film grain. |
| High-Speed B&W | Strong monochrome grain. |
| Silver Emulsion | Irregular grain with visible particle structure. |
| Color Negative | Grain with restrained color variation. |
| Dual Emulsion | A mix of fine and coarse photographic grain. |
| Hybrid Emulsion | An even mix of fine photographic emulsion and Gaussian grain, at 50% layer opacity. |
| Velvet | Soft, multiscale texture. |
| Crisp Digital | Sharp noise similar to Add Noise. |
| Gradient Dither | Low-strength blue noise for gradients. |
| Grit | Dense, pronounced texture. |
| Distressed | Irregular clusters with a worn appearance. |
| Cellular Texture | Defined cellular pattern. |

**Gradient Dither** can reduce visible banding when applied before quantization.

## Compatibility and performance

Development testing covered Windows and iPad. macOS remains unverified. Large canvases, dual-engine presets, and color grain can increase rendering time and memory use. Disable **Live texture preview** if changing settings is slow. Affinity has occasionally closed the script dialog on older iPads during tests with large canvases.

Regular canvases are limited to 33,554,432 pixels and individual artboards to 8,388,608 pixels, with a maximum of 16,384 pixels per side. Each artboard backing bitmap is limited to 256 MiB. Affinity can allocate a bitmap larger than the visible artboard, so the memory limit can apply before the pixel limit is reached.

## Previous versions

[Version 2.0.1](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1)

## License

Released under the [MIT License](LICENSE). MR Film Grain is an independent project with no Affinity or Canva affiliation.
