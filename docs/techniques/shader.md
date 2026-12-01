# Technique: Shader

[← Back to the main README](../../README.md) 

Shaders do two jobs in Blueprint City: they give merged voxel faces their **voxel look**, and they
play the **build animation** without rebuilding any geometry per frame. Everything is a patch on
three.js's standard material (`onBeforeCompile`), so lighting and shadows still work.

## Where each shader sits

```mermaid
flowchart TB
  subgraph Ground["Ground material (render/print.ts)"]
    look[Voxel look<br/>grid lines<br/>per-block tint<br/>strata on cliffs]
    over[Overlays<br/>claims<br/>districts<br/>lots<br/>parks]
    print[Build timeline<br/>print height<br/>paving order<br/>build front glow]
  end
  subgraph Buildings["Building materials (buildings/print.ts)"]
    frame[Frame top<br/>scaffolding pulled down to the deck]
    clad[Clad top<br/>facade climbs, windows light up]
  end
  tex[(Data textures<br/>one texel per column)] --> over
  tex --> print
  timeline([Timeline 0 → 1]) --> print
  timeline --> frame
  timeline --> clad
```

| Effect | How | Code |
|---|---|---|
| Voxel grid on merged faces | Block outlines, a slight per-block tint and strata bands worked out per pixel from the world position; lines fade where a voxel is under about 4 pixels, so the ground never shimmers | [`render/print.ts`](../../site/src/world/render/print.ts) |
| The voxel look on everything else | The same lines and tint on the buildings, park props, plants, animals and vehicles, from each vertex's cube coordinates (`aVoxel`) on the thing's own grid, so a turned car or a walking person shows its cubes square to its edges; plants' leaves vary more per cube | [`render/voxelLook.ts`](../../site/src/world/render/voxelLook.ts) |
| Overlays | The claim, district and lot maps uploaded as data textures (one texel per column) and tinted in the fragment shader | [`render/print.ts`](../../site/src/world/render/print.ts) |
| Printing the terrain | A vertex patch pulls every vertex above the print height down to it, so the unprinted part becomes a flat glowing cap; shadows use the same patch | [`render/print.ts`](../../site/src/world/render/print.ts) |
| Paving the streets | Each column's paving order is one value in a texture; the shader compares it to the timeline, so streets spread out from the plaza with a glowing front | [`terrain/buildup.ts`](../../site/src/world/terrain/buildup.ts) |
| Constructing buildings | Two heights per building: the frame rises a storey ahead as scaffolding, the finished facade climbs behind it and each storey's windows light up once clad | [`buildings/print.ts`](../../site/src/world/buildings/print.ts) |
| Neon, windows and lamps | Unlit (basic) materials: a building's glowing parts are one mesh with vertex colors; vehicle lamps are instanced with per-instance colors, so brake lights flare | [`buildings/render.ts`](../../site/src/world/buildings/render.ts)<br>[`render/life.ts`](../../site/src/world/render/life.ts) |

## How it looks

| Build animation: terrain printed as concrete | Overlays: districts and parks |
|---|---|
| ![Build animation](../../site/src/world/screenshots/2026-10-27-concrete-build.webp) | ![Districts and parks overlay](../../site/src/world/screenshots/2026-10-12-districts-parks.webp) |

| Lots overlay over the streets | Finished city at night |
|---|---|
| ![Lots overlay](../../site/src/world/screenshots/2026-10-28-lots-filled.webp) | ![City](../../site/src/world/screenshots/2026-10-28-city-after-grading.webp) |

## Challenges and learnings

### 1. A studio, not a city, for learning shaders

The first version of Week 4 was a rainy voxel cyberpunk city with eight swappable shading
strategies. It looked good but taught little. Grime, lit windows, neon and wet streets were added
on top of every strategy, so moving a slider barely changed the picture. And a voxel face points in
only six directions, so techniques that depend on smooth normals (cel bands, fresnel, matcap)
hardly showed. I removed it and built [Week 4's studio](../../site/src/weeks/week04-shaders/README.md)
instead: one calm scene, one material, and nothing on screen that is not a technique you chose.
The city's own shaders came later, with only the voxel look and the build timeline on them.

| The first version: a voxel city | The studio: one technique at a time |
|---|---|
| ![The earlier voxel city version of Week 4](../../site/src/weeks/week04-shaders/screenshots/截圖%202026-09-29%2022.56.25.png) | ![Shader Studio](../../site/src/weeks/week04-shaders/screenshots/截圖%202026-09-30%2008.35.24.png) |

### 2. The cubes disappear when faces are merged

Greedy meshing merges equal faces into large quads, so a wall 20 m wide is one flat face with no
cubes in it. Instead of building the cubes as geometry, the ground shader draws a line round every
voxel and tints each one a little, per pixel, from the world position. The lines fade out where a
cube covers fewer than about 4 pixels, so the ground reads as flat color from far away and nothing
shimmers when the camera moves.

![The street view: every voxel near the camera has its line and tint, and the ground far away reads as flat color](../../site/src/world/screenshots/2026-11-30-street-voxel-look.webp)

*The street view (`/world`, key 5): near the camera each voxel has its line, and farther away the lines fade out and the ground reads as flat color.*

### 3. Only the ground looked like voxels

Buildings, park props, people, animals and vehicles used plain materials, and their sizes were on
no grid: a wall could be 20.3 voxels wide, an arm was 0.42 × 0.48 voxel, and a person (about 5
voxels tall) was too small to show a single cube at the ground's grid. The vehicles were also glossy
(roughness 0.45) next to the matte ground (0.92). The fix has three parts:

- Each vertex carries where it lies on its own box's cubes (`aVoxel`), so a turned building, a
  swinging arm or a car shows cubes square to its own edges.
- Small things and everything alive use fine voxels (a quarter voxel).
- Every box is snapped to the grid, the cubes are counted from the building's own origin so
  neighbors line up, and the vehicles are matte.

It costs nothing per frame, because the shader draws the cubes. Same camera, before and after:

| View | Frame (median) | Draw calls | Triangles |
|---|---|---|---|
| Whole city, before | 21.6 ms | 465 | 6.40 M |
| Whole city, after | 19.7 ms | 389 | 6.40 M |
| Street, before | 16.7 ms | 308 | 4.34 M |
| Street, after | 16.6 ms | 252 | 4.35 M |

| The park view | People (Follow view) |
|---|---|
| ![The park view: trees, benches, fences, lamps and the fountain all show their cubes](../../site/src/world/screenshots/2026-11-30-park-voxel-look.webp) | ![People on a street drawn on fine voxels, with Person 219 ringed in cyan](../../site/src/world/screenshots/2026-11-30-follow-people.webp) |

*The voxel look on everything: in the park (key 3) the trees, benches, fence, lamps and fountain have their cubes, and in the Follow view (key 6) the people are drawn on fine voxels too.*

### 4. Snapping to the grid made faces flicker

Once every box was on the grid, many details landed in the plane of a wall, frame or pane drawn
before them, and the two faces fought for the same pixels (z-fighting). The flicker check went
from 20 m² to 3,300 m² over the eleven archetypes on 8 seeds. Now each face is compared with the
faces already in its plane, looking the same way, and one that overlaps is drawn a layer (0.02
voxel, about 4 mm) in front of the frontmost it overlaps, at most five layers, so the later part
(the detail) shows. The flicker area fell to 70 m², nearly all of it slivers a layer wide. The
price is that building a building takes about 6 ms instead of 2.

### 5. Watching the timeline found a bug

The build timeline replays the city in the order it is made, and the shader does it without
rebuilding anything: a vertex patch pulls every vertex above the print height down to it, and each
column's paving order is one value in a texture. Watching the river fill showed that the downstream
half of the default river had no water. The river's level only ever falls, and after it passed a
low pit it kept falling below the floor of the plinth, so there was no room for water above the
bed. Four of eight test seeds had dry stretches (the default was only 47% wet). The level now stops
one channel depth (1 m) above the lowest bed, and all eight seeds are fully wet.

### 6. From 39 to 60 fps in the grammar view

The Simulation page draws about 8.7 million vertices. At first it ran at about 39 fps. Three
changes to the view brought it to 60 fps (the display's limit), and the slowest frame went from
33 to 36 ms down to 18 ms:

- **Shadows only when the buildings change.** The light never moves, so the shadow map was drawing
  every vertex a second time each frame for nothing.
- **A plain depth buffer.** A logarithmic one writes each pixel's depth in the shader, which stops
  the GPU from skipping hidden pixels early. The camera's near plane moved from 10 to 20 voxels to
  keep the precision.
- **At most 1.5 device pixels per pixel**, down from 2, with bloom on top.

### 7. From 3D printing to construction

The timeline's last stage first printed each building in thin 0.5 m layers under a cyan line. It
now reads as construction: a frame rises a storey (3 m) ahead as scaffolding, with dark netting,
poles, braces and amber work lights, and the finished facade climbs behind it. Windows light floor
by floor, each as soon as its storey is clad.

![The Buildings stage partway: finished towers by the plaza, and scaffolding frames on the buildings still being clad](../../site/src/world/screenshots/2026-11-30-build-scaffolding.webp)

*The timeline's Buildings stage at about 93%: towers by the plaza are finished, and on the right the frames with their yellow scaffolding are still climbing.*

## In the development log

- [The build timeline, and buildings on the lots](../../site/src/world/README.md#5-the-build-timeline-and-buildings-on-the-lots-14-october)
- [Buildings built storey by storey](../../site/src/world/README.md#6-buildings-built-storey-by-storey-26-october)
- [One concrete city, and landscaped parks](../../site/src/world/README.md#7-one-concrete-city-and-landscaped-parks-27-october)
- [The voxel look on everything, and street lamps](../../site/src/world/README.md#17-the-voxel-look-on-everything-and-street-lamps-18-november)
- Class work it builds on:
  - [Week 4: Shader Studio](../../site/src/weeks/week04-shaders/README.md)
  - [Shaders class notes](../notes/shaders-notes.md)

## References

**In this project**

- [Shaders (class notes)](../notes/shaders-notes.md): the graphics pipeline, shader languages and techniques
- [Week 4: Shader Studio](../../site/src/weeks/week04-shaders/README.md)
- [Shader studio plan](../plans/shader-studio-plan.md)
- [Voxel look plan](../plans/voxel-look-plan.md)

**Outside**

- [The Book of Shaders](https://thebookofshaders.com/) (Patricio Gonzalez Vivo and Jen Lowe): fragment shaders, noise and shaping
- [three.js: Material](https://threejs.org/docs/pages/Material.html): `onBeforeCompile`, the hook used to patch the standard material
- [Meshing in a Minecraft game](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/) (Mikola Lysenko, 0fps): greedy meshing, which merges the faces that the shader then draws cubes on
