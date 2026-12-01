# Technique: Building morphology

[← Back to the main README](../../README.md)

Every building is generated, not modeled: an **archetype** (a set of rules for its massing) is
filled in with **reusable parts** (facades, balconies, signs, rooftop gear, shop fronts) and
sized to the lot it stands on. Eleven archetypes make up the library, previewed at `/buildings`.

A second way to make buildings, the **building grammar** (`/grammar`), derives one rule by rule
from a few parameters, after Class 09's building morphology demo. Its **Simulation** page lays out
streets and lots and grows a grammar building on every lot, with a height map setting how tall
each grows.

## From a lot to a building

```mermaid
flowchart LR
  lot[Lot<br/>district<br/>size<br/>density<br/>facing] --> pick{Archetypes that suit<br/>the district and fit}
  pick --> arch[Archetype<br/>massing rules]
  lot --> size[Room<br/>lot less 0.25 m all round]
  lot --> height[Height<br/>district range × density,<br/>at most 8 × the narrow side]
  arch --> kit[Kit and parts<br/>facades<br/>balconies<br/>signs<br/>rooftops<br/>entrances<br/>shops]
  size --> kit
  height --> kit
  kit --> fit[Fit<br/>try slightly smaller bodies,<br/>keep the one with the fewest<br/>overhangs and clashes]
  fit --> model[Two meshes<br/>lit body + glowing parts]
```

## The library

| Archetype | Districts | Smallest side |
|---|---|---|
| Corporate Megatower | core | 12 m |
| Neon Commercial Tower | commercial | 6 m |
| Residential Skyscraper | megablock, core | 6 m |
| Research Lab Tower | industrial, core | 12 m |
| Modular Apartment Block | megablock | 8 m |
| Twin-Tower Complex | megablock | 14 m |
| Stacked Megablock | megablock, commercial | 8 m |
| Vertical Neighborhood | megablock | 14 m |
| Terraced Residential | wealthy, megablock | 10 m |
| Tower and Annex | megablock, commercial | 12 m |
| Landmark Tower | the plaza only | (one per city) |

![The eleven buildings in the /buildings preview](../../site/src/world/screenshots/2026-10-13-building-library.webp)

| Corporate Megatower | Research Lab Tower | Stacked Megablock |
|---|---|---|
| ![Corporate Megatower](../../site/src/world/screenshots/2026-10-13-corporate-megatower.webp) | ![Research Lab Tower](../../site/src/world/screenshots/2026-10-13-research-lab-tower.webp) | ![Stacked Megablock](../../site/src/world/screenshots/2026-10-13-stacked-megablock.webp) |

## Rules worth knowing

- **Cheap depth.** A wall is a dark glass core set back by the window depth, with piers and floor
  bands in front: real window cavities from a few dozen boxes per wall.
- **Two draw calls per building.** Its lit body and its glowing parts (windows, neon, signs) are
  two geometries sharing two materials.
- **Clean geometry.** Development checks find faces sharing a plane (flicker) and parts running
  into each other (clashes); every cut face is nudged by its own hair-width offset.
- **Kept inside the lot.** Each box is clipped to the room, so awnings, signs and balconies never
  hang over the sidewalk; the body is sized so the whole building fits.
- **Where a building goes** is decided by the lots: see
  [Network](network.md) for districts and lots, and the
  [development log](../../site/src/world/README.md#2026-10-28-filling-the-gaps) for how small lots
  are merged and gaps filled.

## The building grammar

A building is not modeled but derived. The rules expand top down, and every choice is either a
parameter on the left panel or a draw from the seed:

```mermaid
flowchart TD
  b[BUILDING] --> plan[PLAN<br/>bar<br/>L<br/>U<br/>stepped]
  b --> base[BASE<br/>pier, ground pattern, pier<br/>mirrored]
  b --> shaft[SHAFT<br/>one stage, or Stepped's three]
  b --> top[TOP<br/>parapet + roof + crown]
  shaft --> floor[FLOOR × n<br/>pier, upper pattern, pier<br/>mirrored]
  floor --> bay[Bays<br/>A window<br/>B blank<br/>C door<br/>S shop<br/>N sign<br/>V service]
  bay --> a[A → window or balcony<br/>drawn window by window]
  top --> roof[ROOF<br/>gear<br/>garden<br/>billboard<br/>helipad]
  top --> crown[CROWN<br/>none<br/>band<br/>cap]
```

- **Bays fill the front exactly.** n = floor((frontage − pier) ÷ bay width), and the bays stretch
  to fill it. Every front is mirrored, so an odd middle bay becomes the door on the ground floor.
- **Patterns are drawn, not typed.** The upper floors get two to four letters (always opening with
  a window), the ground floor two or three (always opening with a shop). Signs take up to 30% of
  the columns, each paired with its mirror.
- **Balconies are a stochastic rule,** A → window | balcony, drawn per window, so the slider adds
  them a few at a time rather than whole columns.
- **Each place draws its own numbers** (face, floor, bay), so moving one slider changes only what
  it reaches, and Randomize changes nothing but the draws.
- **The plan is rectangles.** L and U are wings round a court open to the street; Stepped rises in
  three stages, each 2 m back, leaving parapeted terraces. Facades run along the outline, with a
  column at each outer corner.

The right panel says what the rules made in plain words: the shape, the top, both floors' bays,
the street front, the windows and the signs.

| Default (Bar, gear roof) | Stepped, glass, garden roof, neon band |
|---|---|
| ![A grammar building with the default settings](../../site/src/world/screenshots/2026-11-16-grammar-building.webp) | ![A stepped grammar building with a garden roof](../../site/src/world/screenshots/2026-11-16-grammar-stepped.webp) |

### Simulation: a map drives the height

`/grammar/simulation`, after Class 09's city morphology demo, is the assignment's other half:
maps drive each building's height, and lots drive its size.

1. **Streets** make a grid on flat ground. With Irregularity on, each band of blocks staggers its
   own cross streets into T junctions.
2. **Blocks** are two rows of lots back to back, each row facing its own street.
3. **Lots** are cut at the frontage and jittered. The building's body is the lot less its
   setbacks, which start just past what the grammar's balconies and awnings reach.
4. **A hidden Perlin field** sets the height, from Min to Max, sharpened by Contrast, and capped at
   8 × the body's narrower side (the city's slender rule).
5. **Each lot draws its own grammar settings** to suit its size and height: courts on wide lots,
   steps on tall ones, glass and helipads high up, gardens low down.

| The height map (Buildings: None) | Masses |
|---|---|
| ![Lots tinted by height on the city's Height tint scale](../../site/src/world/screenshots/2026-11-16-simulation-height-map.webp) | ![Each lot's massing as boxes](../../site/src/world/screenshots/2026-11-16-simulation-masses.webp) |

![Every lot's grammar building](../../site/src/world/screenshots/2026-11-16-simulation-grammar.webp)

Grammar view builds about 200 buildings in under half a second without dropping below 60 fps:
- Web Workers build them off the main thread, from the middle out.
- At most 300k vertices go to the GPU per frame.
- Masses stand in for lots still waiting, and for every lot while a slider is dragged.
- The shadows are redrawn only when the buildings change.
- Grammar view stops at 10M vertices, and the lots farthest out keep their masses.

The plan: [building-grammar-plan.md](../plans/building-grammar-plan.md). The code:
[`grammar.ts`](../../site/src/world/buildings/grammar.ts) and
[`massing.ts`](../../site/src/world/buildings/massing.ts) for the rules, and
[`block.ts`](../../site/src/world/buildings/block.ts) for Simulation's layout.

## Challenges and learnings

Numbers come from the checks built into the building code (`findOverlaps` for faces sharing a
plane, `findClashes` for parts running into each other) and from runs on seeds such as `blueprint`,
`harbor` and `neon7`.

### 1. Details that flickered and clashed

Most of the first day with the library went into making the details hold up close. Faces sharing a
plane flickered as the camera moved. Every part now stands a fraction of a voxel proud of its wall,
and `findOverlaps` measured the result: from 700 to 2,300 m² per building down to under 1 m² on
most. A second check, `findClashes`, found rooftop gear piled up, balconies inside skybridges, trees
in walls and a bench under the awnings. Optional details now go only where they have room (or retry,
or are left out), and skybridges reserve their space before the facades are dressed. Blade signs that
floated in front of windows now hang from a pier or corner column of their own mass.

### 2. Buildings with no front door

An audit found that only two buildings had their own doors; the others reached the street only
through shops. Now every building has a ground entrance facing the street, in one of five styles
after real types (glass doors, a revolving door, a porte-cochère, a portico and a Hong Kong *tong
lau* gated stair hall), and a check confirms a clear walkway to the lot edge on 8 seeds. Shops also
stopped being on all four sides: only the street side has them, and the other sides are service
walls with a back door and vents.

### 3. Buildings that spilled over their lots

Most lots are only 6 m across, and no model was built narrower than 6 m, so what stuck out of the
walls reached past the lot: entrances up to 2.6 m, signs 2.5 m, awnings 1.4 m, balconies 1 m, over
the sidewalks and stairs. On `blueprint`, 109 of 150 buildings had a part past their room. Now the
body is built smaller than the room, so awnings and signs have that strip to stick out into, and
every box is cut at the room's edge. A building that builds badly at one size (flicker, clashes)
tries a short list of other sizes and keeps the cleanest. After the change, no part is past its room
on three seeds, and part clashes fell from 0 to 108 to 0. The price is that building the models takes
about four times as long (1 s for `blueprint`).

### 4. Height first, then the building

A lot's building used to be picked by its district and footprint, and its height was set afterward,
so a building could be asked for a height it never builds at. I built every archetype at heights from
12 to 120 m and measured what it actually reaches. Three have a floor they never go under (the
Corporate Megatower about 36 m, the Stacked Megablock 32 m, the Residential Skyscraper 46 m). Now the
height comes first, is sorted into low-rise, mid-rise or high-rise, and the building is picked to suit
both. The old pick had put the Residential Skyscraper on megablock lots zoned 31 to 35 m, where it
builds 46 m. On `blueprint`, Residential Skyscrapers went from 61 to 10 and Modular Apartment Blocks
from 7 to 51.

| 16 m | 40 m | 90 m |
|---|---|---|
| ![The whole building library built 16 m tall](../../site/src/world/screenshots/2026-11-30-library-16m.webp) | ![The whole building library built 40 m tall](../../site/src/world/screenshots/2026-11-30-library-40m.webp) | ![The whole building library built 90 m tall](../../site/src/world/screenshots/2026-11-30-library-90m.webp) |

*The whole library at one height each (`/buildings?h=16`, `?h=40` and `?h=90`): some archetypes read well at every height, and others only at a few.*

### 5. A facade that reshuffled on every slider move

In the first grammar, every lit window, shop front and awning drew from one running sequence of random
numbers, so any change that added or removed a draw reshuffled the whole building. Now each bay draws
from its own generator, keyed by its side, floor and place in the row. Changing the window size keeps
the same windows lit, and adding floors leaves the ones below as they were. The walls also got
cheaper: four boxes around every window took 119 ms and 215k triangles for 46 floors on 40 × 40 m.
Cutting each floor's wall into strips at the window edges took that to 20 ms and 108k triangles.

### 6. Most lots are too small for balconies

Putting grammar buildings on the city's lots broke the balcony's 1.13 m of clearance on most of them.
Each face now measures how far it is from the room's edge: a face with less room than a balcony's
reach gets no balconies (so the sides read as party walls), blade signs and awnings shorten to the
room, and anything else is cut at its edge. The grammar also turned out much faster than the library:
all 107 lots on `blueprint` build in 125 ms, where the library's `fitBuilding` took about 1.1 s,
because it tries up to ten body sizes per lot. So no Web Workers were needed in the city (they were
needed in the Simulation page, with more buildings).

![Grammar buildings by the plaza: tall fronts with lit windows, roof gardens, and balconies only on some faces](../../site/src/world/screenshots/2026-11-16-city-grammar-close.webp)

*Grammar buildings by the plaza (16 November): the faces without room have no balconies.*

### 7. Towers with slots between them

Each building kept 0.5 m of its lot clear on every side, and lots kept a 1 m alley on every side too,
so a street front read as a row of towers with slots between them. Three changes closed the gaps:
lots side by side share an edge, lots deepen up to 40 m and then grow into free land behind them, and
a building stands only 0.25 m in from its side edges. On `blueprint`, footprints went from 63% to
81% of the lot area.

### 8. Buildings too big for the people

People are drawn to the scale of the streets (about 1.3 m, standing in for 1.75 m), but the buildings
were drawn at full size, so a 3 m storey stood more than two people tall and a window was as tall as a
person. The city's buildings are now built at full size and the finished model is scaled by 0.75, so
that every rule and part keeps its proportions. I tried scaling each size on its own first, which
rounded the sizes to the quarter-voxel grid and made parts run into each other. A storey is now drawn
2.25 m, about 1.75 people tall, and the same height limit holds a third more floors. `blueprint` at
140 m went from 3.1M to 5.8M vertices.

| Before (full size) | After (the people's scale) |
|---|---|
| ![A street with people and full-size buildings](../../site/src/world/screenshots/2026-11-16-city-scale-before-street.webp) | ![The same street with buildings at the people's scale](../../site/src/world/screenshots/2026-11-16-city-scale-after-street.webp) |

## In the development log

- [The building library](../../site/src/world/README.md#2026-10-12-the-building-library)
- [Redesigns, entrances and shop fronts](../../site/src/world/README.md#2026-10-13-redesigns-entrances-and-shop-fronts)
- [Buildings on the lots](../../site/src/world/README.md#2026-10-14-buildings-on-the-lots)
- [Buildings stand back from their lot's edge](../../site/src/world/README.md#2026-10-27-buildings-stand-back-from-their-lots-edge)
- [The building grammar, M1](../../site/src/world/README.md#2026-11-12-the-building-grammar-m1)
- [The building grammar, M2: the facade grammar](../../site/src/world/README.md#2026-11-12-the-building-grammar-m2-the-facade-grammar)
- [The building grammar, M3: massing](../../site/src/world/README.md#2026-11-16-the-building-grammar-m3-massing)
- [The building grammar's Simulation](../../site/src/world/README.md#2026-11-16-the-building-grammars-simulation)
- Full library notes: [buildings/README.md](../../site/src/world/buildings/README.md)

## References

**In this project**

- [Building library notes](../../site/src/world/buildings/README.md)
- [Building grammar plan](../plans/building-grammar-plan.md)
- [Grammar city plan](../plans/grammar-city-plan.md)
- [City morphology plan](../plans/city-morphology-plan.md)
- [Town to City: building and terrain mechanics](../analysis/town-to-city-mechanics.md): building placement and footprint rules in the reference game
- [Cozy "off-grid" builders](../analysis/cozy-builders-research.md): how Townscaper builds from tiles

**Outside**

- [Shape grammar](https://en.wikipedia.org/wiki/Shape_grammar) (Wikipedia): the idea of rules that grow a shape from a start shape
- [Procedural modeling of buildings](https://doi.org/10.1145/1141911.1141931) (Müller, Wonka, Haegler, Ulmer and Van Gool, SIGGRAPH 2006): CGA shape, a grammar for building shells with the same split into base, floors and roof
- Class 09's building morphology and city morphology demos: the starting point of the grammar and of Simulation
