# Technique: Terrain

[← Back to the main README](../../README.md) 

The island is a height field on a voxel grid: **928 × 928 columns of 0.25 m voxels (232 m
across)**, generated from a seed. The terrain is natural first (noise, terraces, a river), then the
city reshapes it: streets cut and fill, the blocks between them are smoothed, and every lot is
graded flat for its building.

## Pipeline

```mermaid
flowchart LR
  seed([seed]) --> noise[Noise<br/>Perlin by default,<br/>or ridged<br/>billow<br/>cellular]
  noise --> shape[Shaping<br/>power<br/>ridges<br/>height]
  shape --> terr[Terraces<br/>snapped by slope]
  terr --> river[River<br/>spline channel, flows downhill]
  river --> streets[Streets carve<br/>cut<br/>fill<br/>embankments]
  streets --> smooth[Block smoothing<br/>Laplace membrane]
  smooth --> vox[Voxelize<br/>whole-voxel columns]
  vox --> surf[Surfaces<br/>concrete<br/>ledges<br/>stairs]
  surf --> grade[Lot grading<br/>cut & fill to the median]
  grade --> mesh[Greedy mesh]
```

| Stage | Technique | Code |
|---|---|---|
| Noise and shaping | Week 2's noise stack (one type at a time, Perlin by default; octaves, persistence, lacunarity), then a power curve, ridge folding and a height scale | [`noise.ts`](../../site/src/world/terrain/noise.ts)<br>[`shape.ts`](../../site/src/world/terrain/shape.ts)<br>[`heights.ts`](../../site/src/world/terrain/heights.ts) |
| Terraces | Height snapped to steps scaled by local slope: gentle ground keeps voxel stairs, steep ground becomes shelves and cliffs | [`terraces.ts`](../../site/src/world/terrain/terraces.ts) |
| River | Week 5's spline paths: a centripetal Catmull-Rom curve whose level may only fall, carved into the ground | [`river.ts`](../../site/src/world/terrain/river.ts)<br>[`path.ts`](../../site/src/world/path.ts) |
| Block smoothing | The smoothest surface (Laplace's equation) held at the streets' levels, solved coarse to fine on a pyramid of grids | [`streets.ts`](../../site/src/world/terrain/streets.ts) (`smoothBlocks`) |
| Surfaces | One pour of concrete with grime, pale ledges along drops and stairs on steep slopes | [`surfaces.ts`](../../site/src/world/terrain/surfaces.ts) |
| Lot grading | Each lot cut and filled level to the median of its ground | [`grade.ts`](../../site/src/world/terrain/grade.ts) |
| Meshing | Week 3's greedy meshing: equal faces merged into large quads | [`mesh.ts`](../../site/src/world/terrain/mesh.ts) |

## How it looks

| First terrain: noise on 0.25 m voxels | The island as one pour of concrete |
|---|---|
| ![The first terrain](../../site/src/world/screenshots/2026-10-07-terrain-noise.webp) | ![Concrete terrain mid-build](../../site/src/world/screenshots/2026-10-27-concrete-build.webp) |

| The claim map (who owns each column) | Blocks smoothed, lots graded |
|---|---|
| ![Claims](../../site/src/world/screenshots/2026-10-08-claims-map.webp) | ![Smoothed blocks](../../site/src/world/screenshots/2026-10-28-smoothed-blocks.webp) |

| Terrace strength 0 | Terrace strength 1 |
|---|---|
| ![The neon7 island with Terrace strength 0: smooth hills](../../site/src/world/screenshots/2026-11-30-terraces-strength-0.webp) | ![The neon7 island with Terrace strength 1: flat shelves and cliffs](../../site/src/world/screenshots/2026-11-30-terraces-strength-1.webp) |

*The same seed (`neon7`) with the Terrace strength slider at 0 and at 1. The ground between the streets is smoothed either way, so the difference shows on the hills beyond the city; the streets differ because the ground under them differs.*

## Challenges and learnings

### 1. Erosion did not survive the terraces

Week 2 used hydraulic erosion, so it was the obvious tool for the city. In the plan I wrote that
erosion barely showed after the terraces were applied, and that it was the slowest stage. I dropped
it and carved a deliberate river valley instead, with Week 5's spline path. The valley is visible
and tunable.

### 2. Smaller voxels

I changed the voxel from 0.5 m to 0.25 m so that slopes read as fine voxel stairs and cliffs as
tall stacks of small blocks. The risk was speed. A first test showed that 768 × 768 columns at
0.25 m were fast enough with greedy meshing, so there was no need for a fallback. The island has
since grown to 928 × 928.

### 3. Measure the slope before the terraces

The first ground rules put dirt on slopes. About 60% of the dirt sat on terrace edges, because on a
terraced map every step looks nearly vertical. Reading the slope from the map *before* terracing,
across 3 m, cut this to about 25%, and the dirt now forms patches on genuinely steep hillsides.

### 4. One pour of concrete

At first the ground was grass, dirt and rock, and the city stood in a meadow. A second attempt
painted slabs, asphalt and planter strips over it, which looked like a patchwork. On 27 October I
replaced it all with one concrete, with three rules read from the land: **grime** (stains in large
noise patches), **ledges** (a pale coping where the ground drops) and **stairs** (concrete steps on
steep hillsides). Every step in the ground is faced with a retaining wall, so the terraces read as
built. On three seeds, concrete covers 62 to 74% of the island.

### 5. Blocks became pits

The terraced hill looked good on its own, but once lots were dug down to their lowest ground, the
blocks became pits ringed by tall walls. Two changes fixed it:

- **Smoothing** lets the ground between streets take the smoothest shape that still meets every
  sidewalk at its level (Laplace's equation, solved coarse to fine). It is free within 20 m of
  paving and back to the original hill by 40 m, so the wild terrain beyond the city keeps its
  terraces.
- **Cut and fill** grades each lot to the median of its ground instead of its lowest point.

Measured on three seeds, a lot's cut or fill fell from a median of 2.5 to 3 m to 1 to 1.5 m. On
`blueprint`, steps of 2 m or more between neighboring city columns fell from 2167 to 1676 (23%
fewer).

![The same ground with its buildings, after smoothing and grading](../../site/src/world/screenshots/2026-10-28-city-after-grading.webp)

*The same ground with its buildings (28 October).*

## In the development log

- [Rebuilding the terrain](../../site/src/world/README.md#2026-10-07-rebuilding-the-terrain)
- [City ground](../../site/src/world/README.md#2026-10-27-city-ground)
- [One concrete city](../../site/src/world/README.md#2026-10-27-one-concrete-city-surfaces-rewritten-for-the-cyberpunk-island)
- [Smoother blocks, graded lots, deeper lots](../../site/src/world/README.md#2026-10-28-smoother-blocks-graded-lots-deeper-lots)
- Plan: [terrain plan](../plans/terrain-plan.md)
- Class work it builds on:
  - [Week 2: Noise Grid](../../site/src/weeks/week02-noise-grid/README.md)
  - [Week 3: Voxels](../../site/src/weeks/week03-voxels-volumes/README.md)
  - [Week 5: Paths](../../site/src/weeks/week05-scatter-paths/README.md)

## References

**In this project**

- [Noise and maps (class notes)](../notes/noise-and-maps-notes.md): noise types, fractal Brownian motion, shaping
- [Week 2: Noise grid](../../site/src/weeks/week02-noise-grid/README.md)
- [Week 3: Voxels](../../site/src/weeks/week03-voxels-volumes/README.md)
- [Week 5: Paths](../../site/src/weeks/week05-scatter-paths/README.md)
- [Terrain plan](../plans/terrain-plan.md)
- [Town to City: building and terrain mechanics](../analysis/town-to-city-mechanics.md): how the reference game terraforms

**Outside**

- [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise) (Wikipedia): the default noise
- [Meshing in a Minecraft game](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/) (Mikola Lysenko, 0fps): greedy meshing, used to merge equal faces
- [Centripetal Catmull-Rom spline](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline) (Wikipedia): the river's curve
- [Laplace's equation](https://en.wikipedia.org/wiki/Laplace%27s_equation) and the [Gauss-Seidel method](https://en.wikipedia.org/wiki/Gauss%E2%80%93Seidel_method) (Wikipedia): the smoothing of the blocks
