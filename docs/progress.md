# Progress log

[← Back to the main README](../README.md)

The milestones of Blueprint City, with screenshots. The full dated log, with every screenshot and decision, is in **[site/src/world/README.md](../site/src/world/README.md)**.

| Date          | Milestone                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 2026-10-07    | **Version 1, then a restart.** A complete 14-stage pipeline (`bd582ca`), taken back to an empty diorama and rebuilt on 0.25 m voxels |
| 2026-10-08    | **River and claims.** A river valley from Week 5's splines, and a claim map so each stage keeps off land earlier stages use          |
| 2026-10-09    | **Streets by wave function collapse**, districts and lots                                                                            |
| 2026-10-12    | **Districts like Cities: Skylines**, parks on their own layer                                                                        |
| 2026-10-12/13 | **The building library**: eleven archetypes, four redesigned from real references                                                    |
| 2026-10-14    | **The build timeline** replays the city in the order it is made; buildings placed on the lots                                        |
| 2026-10-26    | **Buildings are built storey by storey**, under scaffolding                                                                          |
| 2026-10-27    | **Landscaped parks**; **inhabitants** (people, pigeons, cats); one concrete city                                                     |
| 2026-10-28    | **Traffic** (cars, vans, taxis, buses); **smoothed blocks** and graded lots; small lots merged and gaps filled                       |
| 2026-10-29    | **One state machine per agent**, each change with its reason; people drawn to the scale of the streets; buses kept moving at corners |
| 2026-11-08    | **City controls**: Build and Layers tabs, one ground color at a time, a timeline of named steps, and a camera toolbar of five views |
| 2026-11-12/16 | **The building grammar** (`/grammar`): bays, facades, massing and roofs derived from a few parameters; **Simulation** grows one on every lot, its height set by a map |
| 2026-11-16    | **Grammar buildings on the city's lots**: every lot in `/world` builds from the grammar, its facades fitted to the room the lot leaves, its district weighting its windows, shops, signs, balconies and roof |
| 2026-11-16    | **Denser lots**: party walls between lots and buildings, deeper lots and a backfill step, so footprints cover 81% of each lot (63% before) |
| 2026-11-16/17 | **Buildings at the people's scale**: the city's buildings, the Landmark included, are drawn at 0.75, as its people are, so a storey stands about 1.75 people tall |
| 2026-11-17    | **The city as a simulation** (Class 09): everyone has a home and a job and goes round a cycle of their own, with no clock; garbage trucks empty the bins into the incinerator, and a missed bin spills a pile that draws the pigeons; a Waste ground color, and the path ahead of any agent you click |
| 2026-11-18    | **Street lamps**: a few along every street, side to side, one every 48 m on each side; amber in the homes, cyan in the core |
| 2026-11-18    | **Everything in voxels**: the buildings, plants, people, animals and vehicles share the ground's cube grid and lines, drawn by the shader, with no slower frame; the plaza is a roundabout round the Landmark |
| 2026-11-19    | **Interface pass**: the overlay at 90%, more readable notes, bigger hit areas, and two new tour steps (the timeline and the camera) |
| 2026-11-20/22 | **Debug view** (key D): the city turns gray in a wave from the plaza and the left panel swaps to the layers; point at the ground to read what the ground color shows there, or at anyone to read what they are doing and why; an Agents lens colors everyone by state |
| 2026-11-22    | **Buses run again**: with the plaza a roundabout, cities such as `blueprint` had no bus routes; routes are now chosen only from streets a bus can come back from |

| Version 1, rainy night (Oct 7) | Districts and parks (Oct 12) |
|---|---|
| ![Version 1](../site/src/world/screenshots/2026-10-07-v1-rainy-night.webp) | ![Districts and parks](../site/src/world/screenshots/2026-10-12-districts-parks.webp) |

| The city with its buildings (Oct 28) | People and traffic (Oct 28) |
|---|---|
| ![The city](../site/src/world/screenshots/2026-10-28-city-after-grading.webp) | ![A bus at its shelter](../site/src/world/screenshots/2026-10-28-bus-stop.webp) |

| The new panel (Nov 8)                                                                                         | The Park view from the camera toolbar (Nov 8)                          |
| ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![The Build tab with an explanation beside the panel](../site/src/world/screenshots/2026-11-08-panel-build.webp) | ![The Park view](../site/src/world/screenshots/2026-11-08-view-park.webp) |

| The building grammar (Nov 16) | Simulation: each lot's massing (Nov 16) |
|---|---|
| ![The building grammar page: parameters on the left, the building, and what the rules made on the right](../site/src/world/screenshots/2026-11-16-grammar-page.webp) | ![The Simulation page in Masses view](../site/src/world/screenshots/2026-11-16-simulation-masses-page.webp) |

![The Simulation page in Grammar view: a grammar building on every lot](../site/src/world/screenshots/2026-11-16-simulation-grammar-page.webp)

The same seed (`blueprint`) and the same camera, before and after the city's lots switched to the
grammar:

| The building library (before) | The building grammar (after, Nov 16) |
|---|---|
| ![Blueprint City with the building library](../site/src/world/screenshots/2026-11-16-city-library-overview.webp) | ![Blueprint City with grammar buildings](../site/src/world/screenshots/2026-11-16-city-grammar-overview.webp) |
| ![Closer: the library's buildings by the plaza](../site/src/world/screenshots/2026-11-16-city-library-close.webp) | ![Closer: grammar buildings by the plaza](../site/src/world/screenshots/2026-11-16-city-grammar-close.webp) |

With each district weighting its lots' draws (the same camera), and the same view over the
Districts ground color:

| Zones drive the grammar (Nov 16) | Districts: core (cyan), commercial (pink), megablock (violet) |
|---|---|
| ![Blueprint City with district-weighted grammar buildings](../site/src/world/screenshots/2026-11-16-city-grammar-zones.webp) | ![The same view over the Districts ground color](../site/src/world/screenshots/2026-11-16-city-grammar-zones-districts.webp) |

With party walls and deeper lots (the same camera), footprints cover 81% of each lot, up from 63%:

![Blueprint City with party walls and deeper lots](../site/src/world/screenshots/2026-11-16-city-grammar-dense.webp)

The buildings drawn at the people's scale (0.75), so storeys, doors and windows stand to the
people as they would at full size (the same street camera):

| Before | After |
|---|---|
| ![A street with people and full-size buildings](../site/src/world/screenshots/2026-11-16-city-scale-before-street.webp) | ![The same street with buildings at the people's scale](../site/src/world/screenshots/2026-11-16-city-scale-after-street.webp) |

The Landmark and the shop fronts around the plaza at the same scale (Nov 17), with the
commercial ground floors lowered to 4.75–5.25 m:

![The plaza, the Landmark and its shop fronts at the people's scale](../site/src/world/screenshots/2026-11-17-plaza-landmark-scale.webp)

The city as a simulation (Nov 17): every building tinted by how full its bin is, and a selected
bus with the blue line of the way it means to take:

| The Waste ground color | A bus and the line of its way ahead |
|---|---|
| ![Blueprint City with every building tinted by its bin, green (empty) to red (full)](../site/src/world/screenshots/2026-11-17-waste-tint.webp) | ![A bus turning a corner, the blue line of its way ahead](../site/src/world/screenshots/2026-11-18-bus-path.webp) |

Street lamps (Nov 18):

![A street lamp at the top of a stepped street, its amber lantern over the road](../site/src/world/screenshots/2026-11-18-street-lamp.webp)

The debug view (Nov 20 to 22) has its own page: [Technique: Debug view](techniques/debug-view.md).

## Plans

- [terrain plan](plans/terrain-plan.md)
- [town plan](plans/town-plan.md)
- [shader studio plan](plans/shader-studio-plan.md)
- [city controls plan](plans/city-controls-plan.md)
- [building grammar plan](plans/building-grammar-plan.md)
- [grammar city plan](plans/grammar-city-plan.md)
- [city simulation plan](plans/city-simulation-plan.md)
- [street furniture plan](plans/street-furniture-plan.md)
- [voxel look plan](plans/voxel-look-plan.md)

