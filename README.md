# MR Film Grain 3.0

MR Film Grain is a free, open-source script for Affinity. It puts grain on a separate pixel layer and saves the settings there, so you can come back and adjust it later. Try one of the 16 presets first, or mix two grain algorithms if you want more control over how the texture is built.

**[Download MR Film Grain 3.0 (.afscripts)](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/download/v3.0.0/MRFilmGrain3.0.afscripts)**

[Before & after](#before--after) · [Controls](#controls) · [JavaScript source](MRFilmGrain.js) · [Changelog](CHANGELOG.md)

## Installation

You'll need **Affinity 3.3 or later** with scripting enabled and an RGB/8 or RGB/16 document.

1. Download [MRFilmGrain3.0.afscripts](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/download/v3.0.0/MRFilmGrain3.0.afscripts).
2. In Affinity, open **Scripts Library** and choose **Import Scripts…** from the panel menu.
3. Select the downloaded file. If Affinity prompts you the first time you run it, choose **Trust & Run**.

You can also run the [JavaScript source](MRFilmGrain.js) in Affinity's script editor or install it with [Affinity Script Manager](https://github.com/JiriKrblich/Affinity-script-manager).

## Before & after

The examples use customized presets with stronger grain so the difference is visible on GitHub. Click an image to open its file page and download the original PNG.

### Fine 65mm on a portrait

Look for the fine grain on the dark jacket and in the soft shadows around the face.

**Before**

[![Portrait before grain](images/Woman_Before.png)](images/Woman_Before.png)

**After**

[![Portrait with customized Fine 65mm grain](images/Woman_After_Fine65mm.png)](images/Woman_After_Fine65mm.png)

Photo by [Dishant Chudasama on Pexels](https://www.pexels.com/photo/abstract-nighttime-portrait-with-motion-blur-effect-40129515/).

### Coarse 16mm on a night photo

The larger grain is easiest to see in the trees and the dark water around the reflections.

**Before**

[![Zell am See at night before grain](images/Lake_Before.png)](images/Lake_Before.png)

**After**

[![Zell am See at night with customized Coarse 16mm grain](images/Lake_After_Coarse16mm.png)](images/Lake_After_Coarse16mm.png)

Photo by [Martin Leitgeb on Pexels](https://www.pexels.com/photo/scenic-night-view-of-zell-am-see-lakeside-village-39407843/).

### Classic 35mm on geometric artwork

Check the lit faces of the panels. The grain gives those smooth areas some texture while the pattern stays clearly defined.

**Before**

[![Panels before grain](images/Panels_Before.png)](images/Panels_Before.png)

**After**

[![Panels with customized Classic 35mm grain](images/Panels_After_Classic35mm.png)](images/Panels_After_Classic35mm.png)

### Velvet on a gradient

The grain stays soft across the transition from cyan through red.

**Before**

[![Gradient before grain](images/Gradient_Before.png)](images/Gradient_Before.png)

**After**

[![Gradient with customized Velvet grain](images/Gradient_After_Velvet.png)](images/Gradient_After_Velvet.png)

## Usage

Open a document and run **MR Film Grain 3.0**. Pick a **Style** preset or adjust the **Primary grain** and **Secondary grain** settings, then click **OK**. Affinity applies the result on a pixel layer called **MR Film Grain 3** using the **Linear Light** blend mode.

Run the script again in the same canvas or artboard to reopen the settings. Keep the grain layer at the top level of that canvas or artboard so the script can find it. In a document with several artboards, select an artboard or one of its layers before running the script. Each artboard gets its own grain layer and settings.

**Cancel** discards preview changes. Use **Undo** after clicking **OK** to revert the applied change. If you're switching from 2.0, hide or remove the old grain layer before applying 3.0. Layers made with 2.0 keep their original settings and need to be replaced manually.

## Controls

Start with **Scale** and **Amount**. Scale sets the size of the grain, and Amount sets the opacity of the grain layer. If you like the scale but want more separation between the light and dark parts of the texture, raise **Contrast**. Use **Tonal response** when the grain looks good in one part of the image but needs to be lighter in another. You can set its strength separately in blacks, shadows, midtones, highlights, and whites.

### Grain structure

Each engine has its own algorithm, scale, and seed. Set **Secondary mix** to 0% to use just the primary engine. Try a fine primary grain with a coarser secondary grain, then bring the second one in gradually. The mix controls what share of the combined variance comes from each engine.

| Control | What it does |
| --- | --- |
| Scale | Sets grain size from 0.1 to 128. At 1, the grain is roughly the size of Affinity's Add Noise. |
| Seed | Changes the pattern. The same seed and settings reproduce it. |
| Density / coverage | Sets how much of the surface the particles or structures cover. |
| Size variation | Controls how much particle sizes differ. |
| Clustering | Groups particles together. |
| Irregularity | Changes the shape of individual particles or structures. |
| Softness | Softens the grain structure. |

The available controls depend on the algorithm. Some offer bandwidth and spectral shaping, directionality and orientation, or octaves, persistence, and lacunarity. At very small scales, some particle-shape controls have less visible effect.

### Strength and color

| Control | What it does |
| --- | --- |
| Amount | Sets grain layer opacity from 0–100%. |
| Contrast | Sets contrast within the grain itself from 0–300%. |
| Chroma | Adds color variation from 0–100%, taking the underlying luminance into account. |
| Chroma scale | Sets the size of the color variation from 25–300% of the grain scale. |
| Polarity | Shifts the balance toward darker or lighter grain, from −100% to 100%. |
| Scale relative to canvas | Scales both engines with canvas area, using 1440 × 1920 as the reference. Off by default, so a given scale produces the same grain size in pixels across canvases and artboards. |
| Live texture preview | Regenerates the texture as you edit. Turn it off to defer texture generation until you apply the changes or turn it back on. |

### Algorithms

| Algorithm | What to expect |
| --- | --- |
| Photographic Emulsion | Film-like grain with texture at more than one scale. |
| Silver Halide | Irregular particles inspired by silver-based emulsions. |
| Gaussian | Statistical noise you can spread over a larger area with Scale. |
| Uniform | Noise with a uniform value distribution. |
| Blue Noise | Fine texture with less variation at low frequencies. |
| Fractal | Noise layered across several scales. |
| Cellular | Cell-like shapes. |
| Gabor | Texture with a controllable direction and frequency range. |
| Sparse | Isolated particles and clusters, useful for distressing. |

The renderer generates the texture from pixel coordinates using a reproducible seed. At fine scales, the photographic engines use statistical synthesis and spatial filtering. At larger scales, they generate individual grain particles. The script renders at the document's pixel dimensions with 16-bit precision internally, then adapts the result for RGB/8 or RGB/16.

## Presets

| Style | When to try it |
| --- | --- |
| Default | A starting point for general photo grain. |
| Micrograin | When you want the texture barely visible. |
| Fine Emulsion | Subtle grain on a photo or illustration. |
| Fine 65mm | Fine, dual-scale grain inspired by large-format film. |
| Classic 35mm | Medium-grained texture for photos or artwork. |
| Coarse 16mm | Larger, more obvious grain. |
| High-Speed B&W | Strong monochrome grain. |
| Silver Emulsion | Irregular particles with more visible structure. |
| Color Negative | Subtle color variation in the grain. |
| Dual Emulsion | Fine and coarse photographic grain together. |
| Velvet | Soft grain on smooth surfaces or gradients. |
| Crisp Digital | A sharp texture similar to Add Noise. |
| Gradient Dither | Low-strength blue noise for gradients. |
| Grit | Dense, pronounced texture. |
| Distressed | Irregular clusters for a worn surface. |
| Cellular Texture | A visible cell pattern. |

The film presets are interpretations. **Gradient Dither** can help reduce visible banding when you apply it before quantization. Existing banding has already lost tonal detail.

## Compatibility and performance

Development testing covered Windows and iPad. macOS is still unverified. Full-resolution grain can take longer to render on a large canvas, especially with two engines or color grain. If the dialog feels slow, turn off **Live texture preview** while you adjust settings. On older iPads, Affinity has occasionally closed the script dialog during tests with large canvases.

The script caps a regular canvas at 33,554,432 pixels and an individual artboard at 8,388,608 pixels. Both have a 16,384-pixel limit per side. On an artboard, each backing bitmap is limited to 256 MiB. Affinity sometimes allocates a bitmap larger than the artboard you see, so a document can reach the memory limit even when the visible artboard is within the pixel limit.

## Previous versions

You can still download [version 2.0.1](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1) or get the [original Film Grain macro](https://github.com/MaxsonRichards/affinity-film-grain).

## License

MR Film Grain is free under the [MIT License](LICENSE). It's an independent project with no Affinity or Canva affiliation.
