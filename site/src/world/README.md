# Blueprint City: development log

- [← Back to the main README](../../../README.md)
- [Concept](../../../docs/concept.md)
- [Techniques](../../../docs/README.md#techniques)

> **From empty ground to a working city: built layer by layer, then brought to life by people and traffic.**

Route: `/world` (seed in the URL, for example `/world?seed=blueprint`).

A voxel diorama generated from a seed: terrain first, then a river, a street network, districts
and lots, buildings, and finally the people, animals and traffic that live in it. Every stage has
its own settings on the left panel, and a change reruns only the stages from the one it touched.
The timeline at the bottom replays the city being made, in the order the stages run.

This log keeps the main milestones, oldest first. The smaller fixes are in the git history, and
the problems and measurements behind each technique are on the
[technique pages](../../../docs/README.md#techniques).

## Contents

1. [Version 1, then a restart](#1-version-1-then-a-restart-7-october)
2. [Terrain on 0.25 m voxels, a river and the claim map](#2-terrain-on-025-m-voxels-a-river-and-the-claim-map-78-october)
3. [Streets by wave function collapse, districts and lots](#3-streets-by-wave-function-collapse-districts-and-lots-912-october)
4. [The building library](#4-the-building-library-1213-october)
5. [The build timeline, and buildings on the lots](#5-the-build-timeline-and-buildings-on-the-lots-14-october)
6. [Buildings built storey by storey](#6-buildings-built-storey-by-storey-26-october)
7. [One concrete city, and landscaped parks](#7-one-concrete-city-and-landscaped-parks-27-october)
8. [Inhabitants: people, pigeons and cats](#8-inhabitants-people-pigeons-and-cats-27-october)
9. [Traffic](#9-traffic-28-october)
10. [Smoother blocks and better lots](#10-smoother-blocks-and-better-lots-2728-october)
11. [State machines in three layers](#11-state-machines-in-three-layers-29-october)
12. [City controls, the inspector and the tour](#12-city-controls-the-inspector-and-the-tour-811-november)
13. [Zoning: frontage, a height map and building types by height](#13-zoning-frontage-a-height-map-and-building-types-by-height-1112-november)
14. [The building grammar and its Simulation page](#14-the-building-grammar-and-its-simulation-page-1216-november)
15. [Grammar buildings in the city](#15-grammar-buildings-in-the-city-1617-november)
16. [The city as a simulation](#16-the-city-as-a-simulation-1718-november)
17. [The voxel look on everything, and street lamps](#17-the-voxel-look-on-everything-and-street-lamps-18-november)
18. [The plaza roundabout, and the buses run again](#18-the-plaza-roundabout-and-the-buses-run-again-1822-november)
19. [The debug view](#19-the-debug-view-2024-november)
20. [No more weak seeds](#20-no-more-weak-seeds-22-december)

## Where it stands (29 November)

```text
seed → noise → shaping → heights → terraces → river → claims → hubs → streets → voxelize → surfaces → mesh → districts + lots + parks → zoning → buildings → life
```

- **Terrain:** 232 m across, 0.25 m voxels (928 × 928 columns), land only, with a river.
- **Streets:** wave function collapse from the plaza, with a roundabout round the Landmark.
- **Districts, lots and parks:** Cities: Skylines style, every lot on a street, parks as their own layer.
- **Buildings:** every lot builds from the building grammar, weighted by its district and capped
  by the zoning map, with the Landmark at the plaza, all at the people's scale.
- **Life and simulation:** people, pigeons, cats and traffic, each a state machine; homes and jobs
  with a cycle for everyone; waste carried by garbage trucks to the incinerator.
- **Debug view:** key **D**.
- **Next:** bridges (the town plan's step 7).

Code:

- `terrain/`: one file per stage
- `city/`: parks, building placement, zoning and street lamps
- `buildings/`: the building library (`/buildings`) and the grammar (`/grammar`)
- `life/`: people, animals, traffic and the simulation
- `render/`: the three.js view and the shaders
- `ui/`: the panel, the timeline, the camera toolbar, the inspector and the debug view

---

## Milestones

### 1. Version 1, then a restart (7 October)

The first complete version was a 14-stage pipeline from seed to city: island, terrain, water,
voxels, suitability, districts, roads, growth, buildings, bridges, props, atmosphere and
performance, with one settings tab per course topic. It worked, but it was too much at once and
hard to tune or explain. The same day I took it back to terrain only and then wiped it, to
rebuild the world one step at a time. The code is in the git history at commit `bd582ca`.

| Version 1, rainy night | Version 1, growing through its District phase |
|---|---|
| ![Version 1: the finished city on a rainy night](screenshots/2026-10-07-v1-rainy-night.webp) | ![Version 1: the city partway through its growth](screenshots/2026-10-07-v1-growth-district-phase.webp) |

### 2. Terrain on 0.25 m voxels, a river and the claim map (7–8 October)

- **Smaller voxels:** 0.25 m instead of 0.5 m, so slopes read as fine voxel stairs and cliffs as
  tall stacks of small blocks.
- **Noise and terraces:** Week 2's noise stack, shaped by a power curve and ridges, then snapped
  to terraces by local slope.
- **River:** Week 5's path technique. Control points seek low ground, a centripetal Catmull-Rom
  spline joins them, and the channel is carved with banks. The water level only falls.
- **The center:** one hub by the river, on the flattest ground.
- **The claim map:** every column records who owns it (river, bank, road, verge, plaza), so each
  stage keeps off land that earlier stages use.

| The river and the first street | The same view with the claim map |
|---|---|
| ![The river valley with the plaza and one switchback street](screenshots/2026-10-08-river-first-street.webp) | ![Claims: river, bank, road, verge and plaza](screenshots/2026-10-08-claims-map.webp) |

### 3. Streets by wave function collapse, districts and lots (9–12 October)

The street network went through three designs in two days: point to point (sharp angles and
crossings away from junctions), grown from the plaza (sparse on hilly seeds), and finally
**wave function collapse**: street tiles on a 20 m grid, solved outward from the plaza. Three to
five avenues run straight out of the plaza at a 15% grade at most, and side streets may climb 25%.

Then the **district map** says what kind of building belongs where, from access to the plaza,
street frontage, distance to the river and slope. On 12 October it became more like
*Cities: Skylines*:

- the city always starts on the side of the river with more land;
- every lot fronts a street;
- districts are smoothed into a few whole areas;
- parks are a layer of their own.

| Streets and districts (9 October) | Districts and parks (12 October) |
|---|---|
| ![Districts and lots over the street network](screenshots/2026-10-09-wfc-streets-districts.webp) | ![Districts in a few whole areas, and round parks on their own layer](screenshots/2026-10-12-districts-parks.webp) |

### 4. The building library (12–13 October)

A library of cyberpunk voxel buildings, previewed at `/buildings`. Every building is made from a
shared kit of parts (recessed windows, balconies, signs, rooftop gear, shop rows and entrances),
is seeded, takes a few milliseconds to build and is two draw calls.

- **Eleven archetypes**, four of them redesigned from real references.
- **Holding up close:** a check for faces sharing a plane (flicker) brought it from 700 to
  2,300 m² per building down to under 1 m², and a second check finds parts running into each other.
- **A way into every building:** an audit found that only two buildings had their own doors.
  Now every building has a ground entrance facing the street, in one of five styles after real
  types, and only the street side has shops.

![The eleven buildings in the /buildings preview](screenshots/2026-10-13-building-library.webp)

### 5. The build timeline, and buildings on the lots (14 October)

The timeline now replays the city in the order it is made, over 8 s: printing the terrain,
carving and filling the river, building the plaza, and growing the streets out from it with a
glowing build front. Paving order is one value per column, which the ground shader reads, so
nothing is rebuilt per frame.

Watching the river fill showed that the downstream half of the default river had no water. Four
of eight test seeds had dry stretches; the water level now stops one channel depth above the
lowest bed, and all eight are fully wet.

The library also stands on the city: each lot gets one building that suits its district and fits
it, its height following the district but never more than 8 times its narrower side. The
Landmark stands at the center of the plaza. The timeline has a last phase, **Raising buildings**.

### 6. Buildings built storey by storey (26 October)

The last stage of the timeline used to 3D-print each building in thin layers. It now reads as
construction: a frame rises a storey ahead as scaffolding (dark netting, poles, braces and amber
work lights), the finished facade climbs behind it, and each storey's windows light up once it is
clad.

![The Buildings stage partway: finished towers by the plaza, and scaffolding on the buildings still being clad](screenshots/2026-11-30-build-scaffolding.webp)

### 7. One concrete city, and landscaped parks (27 October)

The ground was grass, dirt and rock everywhere, so the city stood in a meadow. Now:

- **The whole island is one pour of concrete**, with three rules read from the land: grime, pale
  ledges along drops, and concrete stairs on steep hillsides. Every step in the ground has a
  retaining wall, so the terraces read as built. Concrete covers 62 to 74% of the island on three seeds.
- **The city's paint** adds what the city laid on it: the plaza's slabs, sidewalks, the quay
  along the river, the lots' pads, and the parks' lawns and paths.
- **Landscaped parks:** each park takes one of three layouts (cross, loop or grand), with a
  fountain or a pavilion, benches, vending machines, trees and flower beds, each set on a terrace
  of its own on the hillside.

| The island as one pour of concrete | A park |
|---|---|
| ![The build animation partway: the island is concrete from its first layer](screenshots/2026-10-27-concrete-build.webp) | ![A park: trees, benches, a fence, lamps and a fountain](screenshots/2026-11-30-park-voxel-look.webp) |

### 8. Inhabitants: people, pigeons and cats (27 October)

The city is lived in once it is built: 420 people, 150 pigeons and 8 cats, each kind from a
different agent model from Class 08, and each reacting to the others.

- **People:** needs (thirst, rest, company, home) choose a goal in Maslow's order, and people
  walk there on **flow fields**: one search from every place of a kind gives every column its
  way there. The fields are worked out a slice at a time (3 ms a frame).
- **Pigeons:** boids that flock round their roost and land when it is quiet.
- **Cats:** a predator with a 120° cone of vision up to 11 m; it stalks, then sprints.

A step of the whole simulation takes 1.3 to 1.8 ms.

![People on the paths, and pigeons taking off as they pass](screenshots/2026-10-27-inhabitants.webp)

### 9. Traffic (28 October)

Kei cars, vans, taxis and community buses drive on a lane graph: two lanes per street, joined
through junctions by curves. Each vehicle follows the one ahead with the Intelligent Driver
Model, asks for its turn at a junction, and is towed if it is stuck for 45 s.

People and vehicles share the streets: a vehicle stops for anyone its body would pass over,
people wait for a gap at the curb, and on the way home some take the bus (waiting at a shelter)
or hail a taxi. A step of the whole simulation takes about 2 ms.

| A bus at its shelter | A taxi at the curb for its fare |
|---|---|
| ![A bus at its shelter, the people waiting walking to it](screenshots/2026-10-28-bus-stop.webp) | ![A taxi pulled up at the curb for the person who hailed it](screenshots/2026-10-28-taxi-pickup.webp) |

### 10. Smoother blocks and better lots (27–28 October)

- **Buildings stay in their lots:** on `blueprint`, 109 of 150 buildings had a part past their
  lot; now none do.
- **Smoother blocks:** the ground between the streets takes the smoothest shape that meets every
  sidewalk (Laplace's equation), and each lot is cut and filled to the median of its ground. A
  lot's cut or fill fell from 2.5 to 3 m to 1 to 1.5 m.
- **Deeper lots:** blocks shallower than 20 m are no longer split, so the median lot depth went
  from 5.5 to 11 m and the wider archetypes fit.
- **No more small plots, and the gaps filled:** small lots are merged or given up, and a second
  walk along the streets fills the gaps beside bends and at block ends.

| Ground (buildings hidden) | With buildings |
|---|---|
| ![The blocks slope evenly between the streets, and the lots are shallow pads](screenshots/2026-10-28-smoothed-blocks.webp) | ![The same ground with its buildings](screenshots/2026-10-28-city-after-grading.webp) |

### 11. State machines in three layers (29 October)

A person's state was one field with 13 values, which mixed up what they want, what they are
doing and how they are moving. Following how games do it, every agent now has three layers:

- **Goal** (why): the need, after Reynolds' action selection and *The Sims*.
- **Activity** (what): one small state machine, after F.E.A.R.'s "Three States and a Plan".
- **Motion** (how): reported only, after Reynolds' steering.

Vehicles, pigeons and cats use the same shape, and every change of activity records why it
happened. The behavior did not change, but the reasons showed something the old states hid: of
about 1,000 times someone went to rest, only 114 found a free seat.

The same day, people were redrawn at the scale of the streets and vehicles (about 1.3 m instead of
1.66 m), with a big head and swinging arms, so they still read as people from far off.

### 12. City controls, the inspector and the tour (8–11 November)

The panel had grown one setting at a time. Following the patterns on
[component.gallery](https://component.gallery/components/), the controls were reworked:

- **Two tabs:** Build (the settings that change the city) and Layers (what is shown over it).
- **One ground color at a time**, with its legend, instead of overlays that mixed.
- **Explanations on hover**, beside the panel.
- **A timeline of named steps**, and a **camera toolbar** of five views (Overview, Plaza, Park,
  River, Street).
- **The inspector:** click any person, animal, vehicle or building to see what it is doing and
  why, and **Follow** it with the camera.
- **A shortcuts sheet** (`?`), **Space** for the timeline, and a short **tour** each time the city opens.

| The Build tab | The Park view |
|---|---|
| ![The Build tab, with an explanation beside the panel](screenshots/2026-11-08-panel-build.webp) | ![The Park view from the camera toolbar](screenshots/2026-11-08-view-park.webp) |

### 13. Zoning: frontage, a height map and building types by height (11–12 November)

- **Frontage:** every lot records what it faces (an avenue or a side street, a corner, or a lot
  that runs through a block).
- **The height map:** how tall a building may stand now comes from a zoning map, one height
  limit per 2 m cell, from the district's range, density and an avenue bonus, and capped near the
  river and the parks.
- **Building types by height:** the height comes first and the building is picked to suit it.
  Building every archetype from 12 to 120 m showed that some have a height they never go under,
  so the Residential Skyscraper no longer stands on lots zoned under its 46 m. On `blueprint`,
  Residential Skyscrapers went from 61 to 10 and Modular Apartment Blocks from 7 to 51.
- **Zoning settings:** a Zoning section on the panel. A change re-plans the buildings without
  rebuilding the ground (0.27 s on `blueprint`).

### 14. The building grammar and its Simulation page (12–16 November)

A new page, `/grammar`, builds one building from the rules in Class 09 and rebuilds it live as a
slider moves:

```text
BUILDING -> BASE SHAFT TOP
BASE     -> pier [S A]+ pier  (mirrored)
SHAFT    -> FLOOR x n
FLOOR    -> pier [A A]+ pier
TOP      -> parapet + roof
```

- **M1:** the bays (window, blank, door, shop), stretched to fill the front. Each bay draws its
  own random numbers, so moving one slider changes only what it reaches.
- **M2, the facade grammar:** patterns drawn from the seed, signs, and balconies as a stochastic
  rule.
- **M3, massing:** bar, L, U and stepped plans, and roofs (gear, garden, billboard or helipad).
- **Simulation** (`/grammar/simulation`), after Class 09's city morphology demo: a grid of streets
  and lots, and a hidden Perlin field that sets each building's height. About 200 buildings build
  in Web Workers, at 60 fps.

| The building grammar | Simulation: each lot's massing |
|---|---|
| ![The building grammar page: parameters on the left, the building, and what the rules made on the right](screenshots/2026-11-16-grammar-page.webp) | ![The Simulation page in Masses view](screenshots/2026-11-16-simulation-masses-page.webp) |

![The Simulation page in Grammar view: a grammar building on every lot](screenshots/2026-11-16-simulation-grammar-page.webp)

### 15. Grammar buildings in the city (16–17 November)

- **Every lot builds from the grammar.** Each lot draws its own settings to suit its size and
  height. Most lots are too small for a balcony's clearance on every side, so a face without room
  gets no balconies, and signs and awnings shorten to fit. All 107 lots on `blueprint` build in
  125 ms, where the library took about 1.1 s.
- **Zones drive the grammar:** each district weights its lots' windows, shops, signs, balconies and roofs.
- **Denser lots and party walls:** lots side by side share an edge, and lots grow deeper, so
  footprints cover 81% of each lot (63% before).
- **Buildings at the people's scale:** a 3 m storey stood more than two people tall. The city's
  buildings are now built at full size and scaled by 0.75, so a storey stands about 1.75 people
  tall. The Landmark and the shop fronts round the plaza followed the next day.

The same seed and camera, before and after:

| The building library (before) | The building grammar (after) |
|---|---|
| ![Blueprint City with the building library](screenshots/2026-11-16-city-library-overview.webp) | ![Blueprint City with grammar buildings](screenshots/2026-11-16-city-grammar-overview.webp) |

| With party walls and deeper lots | The plaza at the people's scale |
|---|---|
| ![Blueprint City with party walls and deeper lots](screenshots/2026-11-16-city-grammar-dense.webp) | ![The plaza, the Landmark and its shop fronts at the people's scale](screenshots/2026-11-17-plaza-landmark-scale.webp) |

### 16. The city as a simulation (17–18 November)

Class 09's second assignment asks whether the city runs as a simulation. Now it does, as a steady
loop with no clock:

- **Homes and jobs:** megablock and wealthy lots are homes; core, commercial and industrial lots
  are jobs. Each person goes round a cycle of their own: at home, the commute (on foot, by bus or
  by taxi), work, a break out, and home again.
- **Waste:** bins fill by who is inside the buildings; garbage trucks empty the fullest bins and
  haul them to the incinerator; a bin left full for 90 s spills a pile, and the pigeons gather on it.
- **Seeing it:** the **Waste** ground color tints every building by its bin, and clicking any
  agent draws the line of the way it means to go.

To test the loop, I ran `blueprint` without the trucks: the first pile spilled after about four
minutes. With the trucks back, the piles were cleared in about six.

The day after, three fixes made the city's services work as intended:

- **Taxis:** 3 of 27 people who hailed got a ride; after the fix, 18 of 23.
- **Buses:** nobody rode them; now buses halt at the first stop they reach, and people wait while
  a bus is near.
- **Benches and vending machines:** in 300 s, 34 people sat down and nobody bought a drink; after
  the fix, 74 and 92.

| The Waste ground color | A bus and the line of its way ahead |
|---|---|
| ![Every building tinted by its bin, green (empty) to red (full)](screenshots/2026-11-17-waste-tint.webp) | ![A bus turning a corner, the blue line of its way ahead](screenshots/2026-11-18-bus-path.webp) |

### 17. The voxel look on everything, and street lamps (18 November)

Only the ground read as voxels. Now the buildings, park props, people, animals and vehicles have
the same cube lines, drawn by the shader:

- every vertex knows where it lies on its own box's cubes, so a turned car or a walking person
  shows cubes square to its edges;
- every building box is snapped to the grid, and faces in the same plane are layered a few
  millimeters apart, so they do not flicker;
- the animals and vehicles are small voxel models, and the trees sit on whole voxels.

It costs nothing per frame: on the whole city, a frame went from 21.6 ms to 19.7 ms.

The same day, **street lamps** went up: a few along every street, one every 48 m on each side,
amber in the homes and cyan in the core.

| People on fine voxels (Follow view) | A street lamp |
|---|---|
| ![People on a street drawn on fine voxels, one ringed in cyan](screenshots/2026-11-30-follow-people.webp) | ![A street lamp at the top of a stepped street](screenshots/2026-11-18-street-lamp.webp) |

### 18. The plaza roundabout, and the buses run again (18–22 November)

Traffic jammed where the avenues meet the plaza, because every vehicle turned round there. Where
two or more streets meet the plaza, it is now a one-way roundabout round the Landmark. Over
900 s on `blueprint`, the share of the time vehicles near the plaza stood still fell from 51% to 9%.

Buses and garbage trucks are too long for the ring, so on `blueprint` some streets could be
reached but not left, and the city lost all its bus routes. Routes are now chosen only from
streets a bus can drive between in both directions: 2 routes, 12 stops and 8 buses.

### 19. The debug view (20–24 November)

Press **D**, or the magnifier on the camera toolbar, and the city turns gray in a wave from the
plaza, so the only color left is the debug view's own. The left panel swaps to the layers: one
ground color at a time (Districts, Height, Claims, Suitability, Waste or Agents).

- **Point at the ground or a building** and a card says what it is, reads the data under it, and
  ends with **why** the place is as it is. What the card is about lights up in the city.
- **Agents** colors everyone by what they are doing now, and a card says who they are and why.

More on the [Debug view](../../../docs/techniques/debug-view.md) page.

| The city as it is | In the debug view |
|---|---|
| ![The city in color](screenshots/2026-11-29-debug-before.webp) | ![The same view after pressing D: the city is gray and the layers are in the left panel](screenshots/2026-11-29-debug-gray.webp) |

### 20. No more weak seeds (22 December)

Some seeds grew hardly any city: `harbor` had 23 buildings against 111 on `blueprint`. The ground
was not the cause. The streets could reach 67 tiles there, but the collapse closed the plaza's
roads off after 16, and everything not connected to the plaza is erased.

- **Coverage:** if the streets fill less than 70% of the tiles they could reach, the collapse is
  run again with another seed, at most 40 times, and the fullest network is kept. Seeds that were
  already full, such as `blueprint`, keep their streets.
- **Parks by a street:** every park now comes within 8 m of a street. Some stood up to 37 m away.

| 24 seeds | Before | After |
|---|---|---|
| Shortest street network | 0.35 km | 0.77 km |
| Fewest buildings | 23 | 50 |
| `harbor` | 0.35 km, 23 buildings | 1.06 km, 72 buildings |

On 24 more seeds, not used while making the change, no network got shorter and the shortest is
0.84 km. The streets stage takes no noticeably longer.
