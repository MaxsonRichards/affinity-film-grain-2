# MR Film Grain 3.0

**Advanced procedural grain for Affinity. Completely rebuilt from the ground up.**

MR Film Grain 3.0 is a free, open-source script designed for photographers, digital artists and graphic designers who want more control over texture than a conventional noise filter provides. It combines nine independent synthesis algorithms, two freely mixable grain engines, 16-bit texture generation and an extensive set of controls for the character, scale, contrast and color of grain.

From fine photographic emulsion and cinematic texture to subtle gradient dithering, aggressive distressed surfaces and crisp digital noise, the effect is generated procedurally rather than sampled from a fixed texture.

**[Download MR Film Grain 3.0 (.afscripts)](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/download/v3.0.0/MRFilmGrain3.0.afscripts)**

[JavaScript source](MRFilmGrain.js) · [Release notes](CHANGELOG.md) · [MIT license](LICENSE)

Requires Affinity 3.3+ with scripting enabled.

## Before & after

These examples use customized settings based on the named presets. Grain strength is deliberately emphasized for visibility on the web. Open the images at full resolution to inspect the texture.

### Fine 65mm — photographic grain

Fine, multilayered emulsion gives the portrait an organic cinematic texture.

**Before**

[![Portrait before grain](images/Woman_Before.png)](images/Woman_Before.png)

**After**

[![Portrait with customized Fine 65mm grain](images/Woman_After_Fine65mm.png)](images/Woman_After_Fine65mm.png)

Original photograph: [Dishant Chudasama, via Pexels](https://www.pexels.com/photo/abstract-nighttime-portrait-with-motion-blur-effect-40129515/).

### Classic 35mm — graphic texture

Photographic grain adds a tactile finish to clean, geometric artwork.

**Before**

[![Panels before grain](images/Panels_Before.png)](images/Panels_Before.png)

**After**

[![Panels with customized Classic 35mm grain](images/Panels_After_Classic35mm.png)](images/Panels_After_Classic35mm.png)

### Velvet — soft atmospheric texture

A soft, multiscale grain treatment gives smooth color transitions a more physical, atmospheric quality.

**Before**

[![Gradient before grain](images/Gradient_Before.png)](images/Gradient_Before.png)

**After**

[![Gradient with customized Velvet grain](images/Gradient_After_Velvet.png)](images/Gradient_After_Velvet.png)

## A new generation of grain synthesis

Version 3.0 is not an incremental update to 2.0. Its renderer has been redesigned around stochastic particle synthesis, spatial filtering, deterministic coordinate-based sampling and independent control of texture scale and contrast.

The photographic engines combine statistical synthesis at fine scales with explicit particle structures when individual grains become resolvable. This provides a broad continuum from nearly pixel-sized grain to larger, irregular formations without requiring a scanned grain texture.

The two engines can be mixed independently. Each has its own algorithm, scale, seed and applicable structural parameters. Their contributions are balanced by variance so combining fine and coarse textures does not simply add their strengths together.

Grain is synthesized at native pixel resolution with 16-bit output internally, then adapted to the document's supported bit depth. The script creates an editable, separate pixel layer with Linear Light compositing, leaving the original artwork intact.

### Nine distinct algorithms

| Algorithm | Character |
| --- | --- |
| Photographic Emulsion | Organic, multiscale film-inspired grain |
| Silver Halide | Irregular particle coverage inspired by silver-based emulsion |
| Gaussian | Smooth statistical noise with controllable spatial scale |
| Uniform | Uniform-distribution noise |
| Blue Noise | High-frequency texture with reduced low-frequency structure |
| Fractal | Layered, multiscale texture |
| Cellular | Organic cellular formations |
| Gabor | Directional, frequency-selective texture |
| Sparse | Isolated particles and clustered, distressed structures |

The photographic presets are carefully designed film-inspired looks, not measured reproductions of specific film stocks.

## Features

- **Dual-engine synthesis:** combine any two algorithms at independent scales and seeds.
- **Detailed texture shaping:** control density, variation, clustering, irregularity, softness and algorithm-specific parameters.
- **Independent contrast:** adjust intrinsic grain contrast from 0–300%, separately from overall amount.
- **Luminance-aware chroma:** add adjustable color variation with its own spatial scale.
- **Five-point tonal response:** independently control grain in blacks, shadows, midtones, highlights and whites.
- **Polarity:** favor dark or light grain contributions.
- **Consistent pixel scale:** use the same scale across differently sized canvases and artboards, or opt into canvas-relative scaling.
- **16 built-in configurations:** from fine photographic emulsion to stylized material texture.
- **Editable, nondestructive workflow:** rerun the script to reopen saved settings on the same grain layer.
- **Native artboard support:** separate pixel layers and settings for each artboard, with in-place texture updates.
- **Live or deferred preview:** disable live texture generation when working with expensive settings or large documents.

## Installation

1. Download [MRFilmGrain3.0.afscripts](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/download/v3.0.0/MRFilmGrain3.0.afscripts).
2. Open **Scripts Library** in Affinity and choose **Import Scripts…** from its panel menu.
3. Select the downloaded file. On the first run, choose **Trust & Run** if prompted.

Alternatively, use the [JavaScript source](MRFilmGrain.js) in Affinity's script editor, or install it with [Affinity Script Manager](https://github.com/JiriKrblich/Affinity-script-manager).

## Usage

Open a document and run **MR Film Grain 3.0**. Choose a preset or construct your own texture with the primary and secondary engines. Click **OK** to apply.

The script creates a separate **MR Film Grain 3** pixel layer. To edit it again, run the script in the same canvas or artboard. Keep the grain layer at the top level of its target so the script can locate it.

In a document with multiple artboards, select an artboard or a layer inside it before running the script. Each artboard maintains its own settings. Cancel discards preview edits; Undo reverts committed document changes.

Version 3.0 uses its own layer metadata. Existing 2.0 grain layers are not automatically converted; hide or remove the old effect if you want to replace it with 3.0.

## Presets

| Style | Intended use |
| --- | --- |
| Default | Balanced photographic grain |
| Micrograin | Extremely fine surface detail |
| Fine Emulsion | Subtle organic photographic texture |
| Fine 65mm | Refined dual-scale, large-format-inspired emulsion |
| Classic 35mm | Cinematic photographic texture |
| Coarse 16mm | Pronounced film-inspired grain |
| High-Speed B&W | Strong monochrome grain |
| Silver Emulsion | Organic silver-particle texture |
| Color Negative | Restrained chromatic variation |
| Dual Emulsion | Multiscale photographic grain |
| Velvet | Soft, delicate texture |
| Crisp Digital | Sharp pixel noise, similar in character to Add Noise |
| Gradient Dither | Fine, low-strength blue-noise texture |
| Grit | Aggressive granular finish |
| Distressed | Irregular, clustered material-like texture |
| Cellular Texture | Organic cellular detail |

Presets are starting points. Adjust them to suit the image, output resolution and desired character. Gradient Dither is intended to reduce visible quantization artifacts when applied before quantization; it cannot restore tonal detail already lost to banding.

## Controls

### Grain structure

Each engine has a type, scale and deterministic seed. Additional controls appear according to the selected algorithm.

| Control | Function |
| --- | --- |
| Scale | Grain size, from 0.1 to 128. Scale 1 approximates Affinity's Add Noise grain size. |
| Density / coverage | Changes the concentration of particles or structures. |
| Size variation | Adjusts the spread of particle sizes. |
| Clustering | Introduces spatial grouping. |
| Irregularity | Changes particle shape and structural character. |
| Softness | Controls the softness of grain structure. |
| Seed | Selects a reproducible random pattern. |
| Secondary mix | Sets the secondary engine's share of grain variance; 0% uses only the primary engine. |

Depending on the algorithm, additional controls include spectral shaping, bandwidth, directionality, orientation, octaves, persistence and lacunarity. Some geometric controls have less effect when their structures are smaller than a pixel.

### Strength and color

| Control | Function |
| --- | --- |
| Amount | Overall grain layer opacity, 0–100%. |
| Contrast | Intrinsic grain intensity, 0–300%. |
| Chroma | Adds chromatic variation, 0–100%. |
| Chroma scale | Independent color texture scale relative to the grain, 25–300%. |
| Polarity | Biases texture toward dark or light contributions, −100–100%. |
| Scale relative to canvas | Optionally scales both grain engines with canvas area. Off by default; reference resolution is 1440 × 1920. |
| Live texture preview | Generate texture as settings change. Turn off to defer expensive rendering until you apply or enable preview again. |

The five tonal response controls set how strongly the effect contributes across the image's underlying tonal range. They are independent of grain contrast and overall amount.

## Compatibility and performance

Requires **Affinity 3.3 or later** with scripting enabled, in RGB/8 or RGB/16 documents. Development testing included Windows and iPad; macOS has not been independently verified.

Texture generation runs at full resolution. Large documents, complex dual-engine presets and color grain can require additional time and memory, especially on older tablets. Turning off Live texture preview can make editing more comfortable. Intermittent native dialog aborts have been observed during development on older iPad hardware with large canvases.

The script includes protective limits for canvas and backing-raster allocations: approximately 33.55 megapixels for ordinary compositions, 8.39 megapixels for individual artboards, and 256 MiB per native artboard backing bitmap. Affinity's internal raster allocation can exceed the visible artboard dimensions.

## Previous versions

The [2.0.1 release](https://github.com/MaxsonRichards/affinity-film-grain-2/releases/tag/v2.0.1) and [original Film Grain macro](https://github.com/MaxsonRichards/affinity-film-grain) remain available.

## License

Free and open source under the [MIT License](LICENSE). Independent community project, not affiliated with or endorsed by Affinity or Canva.
