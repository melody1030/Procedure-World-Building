# Technique: Network

[← Back to the main README](../../README.md)

The city is organized by networks: the **street network** grown by wave function collapse, the
**districts and lots** zoned along it, and the **graphs agents move on** (a walking map for
people, a lane graph for vehicles).

## From a plaza to a city plan

```mermaid
flowchart TB
  plaza[Center plaza<br/>on the river bank] --> wfc[Wave function collapse<br/>12 street tiles on a 20 m grid,<br/>solved outward from the plaza]
  wfc --> net[Street graph<br/>junctions + center lines]
  net --> levels[Levels<br/>junctions relaxed to the street grade]
  levels --> carve[Carve<br/>cut<br/>fill<br/>sidewalks<br/>curbs]
  carve --> districts[Districts<br/>core<br/>commercial<br/>megablock<br/>industrial<br/>wealthy<br/>parks]
  districts --> lots[Lots<br/>along every street]
  carve --> lanes[Lane graph<br/>two lanes per street,<br/>links through junctions]
  carve --> walk[Walk map<br/>sidewalks<br/>plaza<br/>park paths<br/>roads crossed at a cost]
```

## Streets by wave function collapse

- **Tiles:** empty, straights, corners, T-junctions and a cross, each a 20 m cell.
- **Rules:** edges must match; no U-turns, no 2 × 2 loops, no staircases; arms only on ground
  within the street grade; avenues run straight out of the plaza and off the island.
- **Growth:** the collapse starts at the plaza and grows outward; streets not connected to it are
  erased, so the network is always one piece.
- **Coverage:** a collapse can close the plaza's streets off early. If the streets fill less than
  70% of the tiles they could reach, it is run again with another seed (at most 40 times), and the
  fullest network is kept.

![The 12 street tiles, the 4 dead ends, and the rules: roads must meet roads across an edge, and no U-turns, 2 by 2 loops or staircases](../images/wfc-tiles.svg)

*The tiles and rules of the collapse, drawn from the module definitions in `terrain/wfc.ts`. The four dead ends are allowed only where a street must start, such as the plaza.*

## Districts and lots (Cities: Skylines style)

- **Districts** come from distance to the plaza, frontage, height and the river: a compact core,
  a commercial ring and avenue strips, industrial by the river and the exits, wealthy high
  ground, megablocks elsewhere; parks are their own layer on hilly ground, each within 8 m of a
  street.
- **Lots** are cut along both sides of every street, so every lot fronts one: thin blocks get lots
  running through them, a second walk fills the gaps, corner pockets are packed with rectangles,
  and lots under 8 m are merged with a neighbor or given up.

## Graphs for the agents

| Graph | Built from | Used for |
|---|---|---|
| Walk map | Sidewalks, plaza and park paths (cheap), roads (dearer to cross), rough ground (dearer still) | Flow fields: one Dijkstra search per goal gives every column its way there |
| Lane graph | Each street as two lanes; every lane into a junction linked to every lane out by a curve | Vehicles following lanes, junction reservations, shortest paths for taxis and bus routes |

## How it looks

| Streets by wave function collapse, districts | Lots along the streets |
|---|---|
| ![WFC streets and districts](../../site/src/world/screenshots/2026-10-09-wfc-streets-districts.webp) | ![Lots](../../site/src/world/screenshots/2026-10-12-lots.webp) |

| Small lots merged | Gaps filled |
|---|---|
| ![Lots merged](../../site/src/world/screenshots/2026-10-28-lots-merged.webp) | ![Lots filled](../../site/src/world/screenshots/2026-10-28-lots-filled.webp) |

## Challenges and learnings

### 1. Three designs for the streets

The street network took three designs in two days:

1. **Point to point:** each link was routed on its own. Streets met at sharp angles and crossed
   away from junctions.
2. **Grown:** streets grew from the plaza, steered by a direction field and held to local rules.
   The angles were better, but the network was sparse on hilly seeds and had few closed blocks.
3. **Wave function collapse:** street tiles on a grid, solved outward from the plaza. Edges must
   match, and streets not connected to the plaza are erased, so the network is one piece.

| `blueprint` | `neon7` |
|---|---|
| ![The street network, junctions and lots on the blueprint seed, buildings hidden](../../site/src/world/screenshots/2026-11-30-network-blueprint.webp) | ![The street network, junctions and lots on the neon7 seed, buildings hidden](../../site/src/world/screenshots/2026-11-30-network-neon7.webp) |

*The third design on two seeds: the network, its junctions and the lots along it, colored by district (buildings hidden).*

### 2. The city on the narrow side of the river

The river splits the land in two. At first the center went to the best spot on either side, so on
some seeds the city sat on the narrow strip. Now it always starts on the side with more land.

### 3. Lots: too sparse, then too many alleys

The first lots covered only 13 to 25% of the district land, too sparse for a cyberpunk city.
Packing the leftover land with back lots reached by alleys raised the cover to 48 to 55%, but the
alleys doubled up and climbed cliffs. I removed them. Every lot now fronts a street, as in
*Cities: Skylines*: each side of a street is cut into lots that deepen until they meet the lots
from the street behind, and a second pass fills the corners. The cover is 20 to 41%. Districts
are smoothed into a few whole areas (none under 1,500 m²), like painted districts, and parks are
a layer of their own on top.

### 4. Lots too shallow for any building

For a while almost every building was the same one. The street tiles are 20 m, so many blocks are
two parallel streets one tile apart. Lots from both streets met halfway at about 6 m deep, and
with the 0.25 m gap around a building the room was 5 m, under every archetype's smallest side. So
125 of 155 lots on `blueprint` fell back to the slimmest archetype, whatever their district. Three
changes:

- A block shallower than 20 m is not split. Its lots run through it and front both streets (the
  median lot depth went from 5.5 to 11 m).
- Lots are a district's width in zone cells or one more, and commercial lots are two cells.
- A lot that nothing fits gets its district's slimmest building if it is within 1.5 m of fitting.

On `blueprint` the buildings are now 77 residential skyscrapers, 24 neon commercial towers and a
mix of six other archetypes.

### 5. Small lots and gaps

Lots under 10 m are merged with the neighbor on the same frontage, and a lot still under 8 m is
given up (its ground stays free concrete). Corner lots may be no smaller than 8 m a side (it was
6 m, which gave pockets too shallow to use). On `blueprint` this took 115 lots to 93, and every
lot's narrower side is now at least 8 m. A later step made the street walk run twice, so the
second walk fills the gaps beside bends, at block ends and on the hill inside a loop (96 to 107
lots).

### 6. A lot of 5.9999 m

At the time the smallest lot was 6 m. Measured from their rotated corners, the narrowest lots
came out a hair under (5.9999...), so every 8 × 6 m lot was skipped, and 11 lots on `blueprint`
stood empty. The test now allows 0.01 m. Five seeds were tried and no lot was left empty.

### 7. The plaza as a roundabout

Traffic jammed where the avenues meet the plaza: each ended there, and every vehicle turned round
at the plaza's edge, slowly, in the way of the next. Where two or more streets meet the plaza, it
is now a one-way roundabout round the Landmark. Those on the ring go first, and one coming on
needs room for one more behind it, so the ring never fills. Buses (6 m) and garbage trucks (5 m)
cannot turn in the 3 m beside the Landmark, so they keep turning round at the plaza's edge.

Over 900 s, the share of the time that vehicles within 22 m of the plaza stood still:

| Seed | Before | After |
|---|---|---|
| `blueprint` | 51% | 9% |
| `8ahsrz` | 66% | 40% |
| `neon7` | 29% | 29% (one street joins, so no ring) |

### 8. Buses that could not leave

After the roundabout, `blueprint` and `atlas` had no bus routes at all. Some streets, joined to the
rest only through the plaza, could be reached but not left, and one unreachable hop threw the whole
route away. The route builder now picks only from streets that a bus can drive between in both
directions without the ring. Both cities now have 2 routes, 12 stops and 8 buses (0, 0 and 4
before).

## Code

- [`terrain/streets.ts`](../../site/src/world/terrain/streets.ts)
- [`terrain/wfc.ts`](../../site/src/world/terrain/wfc.ts)
- [`terrain/districts.ts`](../../site/src/world/terrain/districts.ts)
- [`city/placement.ts`](../../site/src/world/city/placement.ts)
- [`life/walk.ts`](../../site/src/world/life/walk.ts)
- [`life/traffic.ts`](../../site/src/world/life/traffic.ts)

## In the development log

- [Streets by wave function collapse, districts and lots](../../site/src/world/README.md#3-streets-by-wave-function-collapse-districts-and-lots-912-october)
- [Smoother blocks and better lots](../../site/src/world/README.md#10-smoother-blocks-and-better-lots-2728-october)
- Plan: [town plan](../plans/town-plan.md)
- Class work it builds on: [Week 5: Paths](../../site/src/weeks/week05-scatter-paths/README.md)

## References

**In this project**

- [Distributions, paths and vector fields (class notes)](../notes/distribution-and-paths-notes.md)
- [Week 5: Paths](../../site/src/weeks/week05-scatter-paths/README.md)
- [Town plan](../plans/town-plan.md)
- [Town to City: building and terrain mechanics](../analysis/town-to-city-mechanics.md): the reference game's road network
- [Cozy "off-grid" builders](../analysis/cozy-builders-research.md): how Townscaper adapts wave function collapse

**Outside**

- [WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse) (Maxim Gumin): the original algorithm
- [Infinite procedurally generated city with the Wave Function Collapse algorithm](https://marian42.github.io/article/wfc/) (marian42): a city built from tiles by WFC, with backtracking
- [Procedural modeling of cities](https://history.siggraph.org/?p=116923) (Parish and Müller, SIGGRAPH 2001): street growth with global goals and local constraints
- [Interactive procedural street modeling](https://web.engr.oregonstate.edu/~zhange/images/street_sig08.pdf) (Chen, Esch, Wonka, Müller and Zhang, SIGGRAPH 2008): street networks steered by a tensor field
- Galin et al., 2010 and 2011: roads as slope-costed shortest paths, and networks that reuse roads (both cited in the town plan)
- [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) (Wikipedia): the search behind the walk map's flow fields
- *Cities: Skylines* (Colossal Order): the painted districts that the district map follows
