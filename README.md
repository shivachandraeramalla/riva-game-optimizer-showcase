# RIVA Game Optimizer

**Blender add-on · 0.3.3 test build · RIVA STUDIOS**

The goal was to reduce a plant mesh without losing the thin stem or changing the outline of the leaves. On this example the High preset reduced triangle count by **61.0%** while retaining **99.7% mean silhouette overlap** across 36 camera angles.

![Turntable of the same plant before and after optimization, from 4576 triangles to 1784](compare.gif)

Both sides show frame 180 of the Plant Grow Lite demo in Blender, with the same camera, lighting and source texture. The turntable shows a static snapshot. The original growth animation stays on the hidden source objects.

## The missing stem

The plant is a hierarchy with an empty parent, ten leaf meshes and a beveled curve for the stem. In 0.3.2 the parent alone gave zero eligible meshes. Selecting everything produced ten optimized leaves while the stem was left out of the exported model.

Version 0.3.3 adds **Select child meshes and curves**. It selects visible geometry beneath the parent so the artist can review it before optimization. The stem becomes a mesh on the optimized copy. The original remains a curve.

| Geometry | Original triangles | Optimized triangles |
| --- | ---: | ---: |
| Ten leaf meshes | 2,560 | 1,280 |
| Stem | 2,016 | 504 |
| **Total** | **4,576** | **1,784** |

## How the comparison was measured

At each angle, the two 380 × 540 renders were turned into foreground masks using an alpha threshold of 128 out of 255. The shared area divided by the combined area gives silhouette overlap. The mean was 99.70% and the lowest was 99.56%. This check measures the outline, so it can miss shading differences or distortion inside a leaf.

## Export checks

| Check | Blender 4.5.10 LTS | Blender 5.3.0 |
| --- | --- | --- |
| Parent selection followed by child selection | 11 parts | 11 parts |
| FBX reimport | 11 meshes, 1,784 triangles | 11 meshes, 1,784 triangles |
| Leaf UV layers and material slots present | Pass | Pass |
| 512 × 512 source exported at 256 and 512 px | Pass | Pass |

The reduced copies passed the game mesh audit with two warnings. Eight coincident stem vertices remain on the converted stem, and the stem base extends 0.0024 Blender units below zero. The test preserves the source placement. Review seams before welding geometry.

The PNG exports retained an alpha channel. The 256 px export has one quarter of the source pixel count. The visual comparison uses the original texture to isolate geometry changes. Unity Editor playback, runtime performance and other asset types were outside this benchmark.

## Project notes

AI-assisted development and testing with Codex. This public showcase contains documentation and rendered media only.

