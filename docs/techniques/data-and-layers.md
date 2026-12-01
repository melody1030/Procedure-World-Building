# Technique: Data and layers

[← README](../../README.md)

What the city is made of, which layer reads which, and what the people and vehicles walk on.
Three pictures: the **scales** the data lives at, the **layers** each stage adds, and what the
**agents** do and choose. Names are the code's own, so each box can be found.

## How the techniques fit together

In the order the city is made:

```mermaid
flowchart TB
  subgraph Terrain
    t1[Noise<br/>terraces] --> t2[River]
  end
  subgraph Network
    n1[Plaza] --> n2[WFC streets] --> n3[Districts<br/>lots]
  end
  subgraph Morphology[Building morphology]
    b1[Archetype by district] --> b2[Fit to the lot]
  end
  subgraph Agents
    a1[People<br/>animals] <--> a2[Traffic]
  end
  t2 --> n1
  n2 -->|cut, fill, smooth| g[Graded ground]
  n3 --> g
  n3 --> b1
  b2 --> a1
  n2 --> a2
  Shader{{Shader: voxel look and build timeline}} -.-> g
  Shader -.-> b2
```

## Scales

Everything is measured in voxels (1 voxel = 0.25 m, [`scale.ts`](../../site/src/world/scale.ts)),
but three kinds of data sit on it, and a stage reads the coarser one to decide and the finer one to
draw.

```mermaid
flowchart LR
  subgraph Column["Per column (928 × 928, 0.25 m)"]
    c1[heights<br/>terraces]
    c2[claims: river, bank, road, verge, plaza, lot, park]
    c3[surfaces<br/>urban paint]
    c4[walk map: ground, links to 8 neighbors]
  end
  subgraph Cell["Per cell (116 × 116, 2 m)"]
    k1[hubs: suitability, buildable, side]
    k2[districts: one per cell]
  end
  subgraph Shape["Shapes, in column coordinates"]
    s1[river: control points → curve]
    s2[streets: center lines, junctions, plaza]
    s3[lots: four corners each]
    s4[parks: paths and props]
    s5[building plans: one per lot]
  end
  Cell -->|decides| Shape
  Shape -->|carved, painted| Column
  Column -->|read back by| Agents[Agents: they walk and drive over it]
```

| Scale | Size | Data | Why this scale |
|---|---|---|---|
| Column | 928 × 928, 0.25 m | Heights, claims, surfaces, the walk map | What is drawn, and what a person stands on |
| Cell | 116 × 116, 2 m | Hub suitability, districts | Coarse enough to decide "what belongs where" cheaply |
| Shape | Vectors in column units | River, streets, lots, parks, building plans | Streets and lots are lines and quads, not cells |
| Building | One lot | A grammar's bays, facades, massing, roof | Built from a few parameters, on the voxel grid |
| Agent | One per person, vehicle, bird, cat | A state machine and a position | Moves over the graphs above |

## Layers: each stage adds one

The generator is one object, `Terrain` ([`pipeline.ts`](../../site/src/world/terrain/pipeline.ts)).
Each stage reads the layers before it and adds its own; a changed setting reruns only the stages
from there on. Rendering never generates anything.

```mermaid
flowchart TB
  seed([seed + parameters]) --> noise[noise field]
  noise --> shaped[shaped field] --> heights[heights] --> terraced[terraced ground]
  terraced --> river[river: path, channel, water]
  river --> claims[claims: who owns each column]
  terraced --> hubs[hubs: where a center may stand]
  claims --> hubs
  hubs --> streets[streets: plaza, main streets, WFC side streets]
  streets -->|carve and fill| columns[columns: final heights and water]
  streets --> claims2[claims, with roads added]
  columns --> surfaces[surfaces: what each column is made of]
  claims2 --> districts[districts per cell → lots along the streets]
  hubs --> districts
  districts --> grading[grading: each lot dug level]
  districts --> parks[parks: paths and props]
  grading --> urban[urban: the city painted onto the surfaces]
  parks --> urban
  surfaces --> mesh[terrain mesh]
  urban --> mesh
  districts --> plans[building plans: archetype and grammar per lot]
  plans --> buildings[buildings]
```

The debug view (key **D**) does not build anything: it turns the world gray and, in the left panel, chooses which of these to draw
([`state.ts`](../../site/src/world/state.ts)). Point at the ground in it and a card reads the data under the mouse; point at someone and it says what they are doing and why.

| Layers tab | Draws | From |
|---|---|---|
| Ground color: Districts | One color per district | `districts` |
| Ground color: Heights | The zoning map's height limit | `zoning` |
| Ground color: Claims | River, bank, road, verge, plaza, lot, park | `claims` |
| Ground color: Suitability | How well a cell suits a center | `hubs` |
| Ground color: Waste | Each building by how full its bin is | `life` |
| Ground color: Agents | Everyone by what they are doing: moving, using or resting, waiting, on a task, alarmed | `life` |
| Network, Lots, Parks | Lines and outlines over the ground | `streets`, `lots`, `parks` |
| Buildings, People | The models | `plans`, `life` |

The overlays are uploaded as data textures, one texel per column, and tinted in the shader
([Shader](shader.md)), so a layer can be switched without rebuilding a mesh.

## What the agents do and choose

Each kind of agent looks at a few things and picks what to do next. Every change is recorded with
its reason, so clicking an agent shows what it is doing and why.

```mermaid
flowchart LR
  subgraph Person["Person: what is due?"]
    direction TB
    p0{a need is due?}
    p0 -->|thirst| p1[go to a vending machine]
    p0 -->|rest| p2[sit on a bench]
    p0 -->|company| p3[gather at the plaza]
    p0 -->|home| p4{how to get there?}
    p4 --> p5[walk<br/>bus<br/>taxi]
    p0 -->|nothing| p6[stroll]
  end
  subgraph Day["Person's day"]
    direction LR
    d1[at home] --> d2[commute] --> d3[work] --> d4[break or go out] --> d5[go home]
  end
  subgraph Animals
    direction TB
    a1[Pigeon: flock, land, fly off when scared]
    a2[Cat: prowl, stalk a pigeon, sprint, flee a person]
  end
  subgraph Vehicles
    direction TB
    v1[Car, van: turn at random]
    v2[Taxi: pick up a fare]
    v3[Bus: loop its route, stop at shelters]
    v4[Garbage truck: empty a full bin, unload]
  end
```

| Agent | What it looks at | What it chooses |
|---|---|---|
| Person | Its needs (thirst, rest, company, home), the time left in its stay | Which need to meet first; how to get home (door, bus or taxi); when to go to work, take a break or go out |
| Pigeon | Its flock, people, vehicles and cats near it | Peck on the ground, or fly (flee) and land again |
| Cat | Pigeons in its cone of vision, people nearby | Prowl, rest, stalk then sprint at a pigeon, or flee |
| Car, van | The road ahead, the vehicle in front, anyone crossing | Which way to turn at a junction; when to brake |
| Taxi | Waiting fares | Which fare to fetch; where to drop them |
| Bus | Its route and the people at its shelters | When to stop and open its doors |
| Garbage truck | How full the bins are | Which bin to empty first; when to unload at the incinerator |

They also react to each other: a person scares a cat or a pigeon, a cat hunts a pigeon, a vehicle
waits for someone crossing, and a missed bin spills a pile that draws the pigeons. The full state
machines are in [Agents](agents.md#state-machines).

## Challenges and learnings

### 1. Stages that must keep off each other's land

Almost nothing in a city like this is scattered freely. Streets wind down the slopes into a plaza and
lamps line the streets, so the order is **network first, then what stands along it**. The backbone
is the **claim map**: one byte per column, written in pipeline order, with values `free`, `river`,
`bank`, `road`, `verge`, `plaza`, `lot` and `park`. A stage may only use the columns that are free,
so later stages keep off what earlier ones took. Two distance fields sit beside it (distance to the
river and distance to the nearest road, capped at about 40 m), so a rule such as "at least 2 m from
a road" is one lookup. The idea follows Horizon Zero Dawn's placement (density maps plus distance
fields plus footprints), as noted in the town plan.

![The claim map: river, bank, road, verge and plaza, each column owned by one stage](../../site/src/world/screenshots/2026-10-08-claims-map.webp)

*The claim map (Show claims, 8 October): the river, its bank, the street, its verge and the plaza.*

### 2. Decide coarse, draw fine

A column is 0.25 m, which is the right size for drawing and for standing on, but far too fine for
asking "what belongs where?". So hubs and routing work on a coarse grid of 2 m cells (116 × 116), each
with its mean height and slope on the river-carved ground, and the districts are decided per cell.
The result is then carved and painted onto the columns. Streets and lots stay vectors (lines and
quads in column units), because a street is not a row of cells.

### 3. Overlays that mixed into nothing

The panel had grown one setting at a time. Districts, claims and suitability each tinted the ground,
and turning on two of them mixed them into a color that meant nothing. They became one **ground
color at a time** (a segmented control with the chosen one's legend under it), and the network, lots,
parks, buildings and people became switches drawn on top, each with a count. The overlays are data
textures with one texel per column, so switching one rebuilds no mesh.

![The Layers tab: one ground color at a time, here Claims, with its legend and the switches for what is drawn on top](../../site/src/world/screenshots/2026-11-08-panel-layers.webp)

*The Layers tab (8 November): one ground color at a time, with its legend, and switches for what is drawn on top.*

### 4. The feedback asked to see the data

At the Week 9 review the feedback was to put more effort into the data structure ("agents are
graphs", scale and layers) and to turn the layers into a debug view you can hover to see details. This
page and the debug view are the answer. Pressing **D** turns the world gray in a wave out from the
plaza (about 0.6 s), so the only color left is the debug view's own, and swaps the left panel to the
layers.

| The city as it is | In the debug view |
|---|---|
| ![The city in color](../../site/src/world/screenshots/2026-11-29-debug-before.webp) | ![The same view after pressing D: the city is gray and the layers are in the left panel](../../site/src/world/screenshots/2026-11-29-debug-gray.webp) |

### 5. A debug view that looked like it had closed

Picking the Waste ground color took the gray away from the buildings, so it read as the debug view
closing. Now the world stays gray and only the walls take the bin colors, because the buildings'
Waste tint is applied after the gray. The same day I removed the Frontage ground color (the lots still
record what they front, which the buildings use) and the None color, so the debug view opens on
Districts.

![The debug view on the Waste ground color: the world stays gray and each building is tinted from green (bin empty) to yellow and red (bin full)](../../site/src/world/screenshots/2026-11-30-debug-waste.webp)

*The Waste ground color in the debug view: the world stays gray, and only the walls take the bin colors.*

### 6. A card that listed data and left you to work it out

The first hover card listed height, slope and owner, and left you to work out what the place was.
Now its title is the thing itself (Lot #12, Main street, Verge, Plaza, Park, River, River bank, Open
ground), the rows follow the kind, and every card ends with a sentence on **why** the place is as it
is: a lot too narrow for its height limit, or open ground that is too steep or river-side to build
on. What the card is about lights up in the city, with thin dashed yellow lines. Slope was removed
from the card because it read 0.00 on everything graded flat.

| Pointing at a building | Pointing at a lot (Districts) |
|---|---|
| ![A building outlined with a dashed yellow box, its card reading its district, use, storeys, height and why](../../site/src/world/screenshots/2026-11-29-debug-building-hover.webp) | ![A lot outlined, its card reading its district, area and why](../../site/src/world/screenshots/2026-11-29-debug-districts-hover.webp) |

### 7. A panel that could not be clicked

Once, in the browser pane, the left panel looked open but clicks fell through to the city. Its
slide-in was left pending by the browser and never started, so hit testing still saw the panel off
screen. I could not reproduce it on demand. The panel now finishes any slide that is still unfinished
0.35 s after it opens or closes (the slide takes 0.3 s). I checked it by pausing the slide at its
start: the panel was unclickable, then recovered by itself.

### 8. Asking an agent what it is doing

Clicking a person, pigeon, cat, vehicle or building opens a card with its state, the state machine's
reason and for how long, and four meters for a person's needs. The **Follow** button flies the camera
to the agent and trails it. The first try put the camera behind the Landmark, so it now keeps the
view's direction if nothing is in the way, and otherwise takes the nearest clear side.

![The inspector card for Car 4: Driving, the reason in quotes and for how long, its task and what holds it back, and a Follow button](../../site/src/world/screenshots/2026-11-30-inspector-car.webp)

*The inspector (click any agent): its activity, the reason the state machine gave and for how long, its task, what holds it back, and the Follow button.*

## Where to read next

- The pipeline and the scales: [Terrain](terrain.md)
- Streets, districts, lots and the agents' graphs: [Network](network.md)
- A building from its rules: [Building morphology](building-morphology.md)
- The state machines and the waste flow: [Agents](agents.md)
- How the layers are drawn: [Shader](shader.md)

## References

**In this project**

- [Week 9 feedback](../analysis/week09-feedback.md): the request for data structure and a debug view
- [Town plan](../plans/town-plan.md): the claim map and the order of the stages
- [City controls plan](../plans/city-controls-plan.md)
- [Debug view plan](../plans/debug-view-plan.md)
- [Distributions, paths and vector fields (class notes)](../notes/distribution-and-paths-notes.md)

**Outside**

- [GPU-based run-time procedural placement in Horizon Zero Dawn](https://www.guerrilla-games.com/media/News/Files/GDC2017_VanMuijden_GPUBasedProceduralPlacementInHorizonZeroDawn.pdf) (Jaap van Muijden, GDC 2017): density maps, distance fields and footprints
- [Procedural generation of villages on arbitrary terrains](https://link.springer.com/article/10.1007%2Fs00371-012-0699-7) (Emilien, Bernhardt, Peytavie, Cani and Galin, 2012): interest maps, behind the suitability score
- [Component Gallery](https://component.gallery/components/): the interface patterns (tabs, segmented control, badge, tooltip, toolbar) used for the controls
