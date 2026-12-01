# Project Concept: Blueprint City

[← Back to the main README](../README.md)

**A procedural voxel diorama where a neon cyberpunk city is made by rules, not by hand: the ground is printed, the streets are paved outward from a plaza, the buildings rise storey by storey, and then people and traffic move in.**

---

## 1. The Idea in One Paragraph

Blueprint City borrows the miniature voxel-diorama style of the game *Town to City*, but turns its tone from a cozy Mediterranean village towards a cyberpunk future. The island is natural first: terraced ground and a river valley, shaped by noise. On it, rules lay out a plaza by the river, grow a street network from it, divide the land into districts and lots, and raise a tall, dense building on every lot. The result is a tabletop diorama of dark concrete, lit windows and neon signs. Every seed makes a different city that still feels hand-built, and a timeline replays how it was made, so the viewer can watch the rules work.

![Blueprint City: a dense grammar-built city by a river, with a Landmark tower at the plaza](../site/src/world/screenshots/2026-11-16-city-grammar-dense.webp)

*Blueprint City on the `blueprint` seed, with the buildings drawn at the people's scale.*

## 2. Inspiration

The visual starting point is *Town to City*: a cozy city builder with a voxel look, where a small village gradually grows into a lively city. What I take from it:

- **The diorama feel:** the world reads as a tabletop model, seen from above and ending in cliff edges.
- **Terraced ground beside water:** the settlement sits on stepped plateaus next to a river.
- **Organic streets:** streets follow the terrain, and a plaza forms where they meet.
- **Readable voxels:** buildings are clearly made of blocks, detailed but never realistic.

What I change is the **tone** and **who does the building**. In *Town to City* a player places every building in a warm, sunlit world. In Blueprint City, **rules build the city** by themselves, and the world is a dense, neon-lit future. The analysis of the game is in [Town to City: building and terrain mechanics](analysis/town-to-city-mechanics.md), and a comparison with Townscaper and Tiny Glade is in [Cozy "off-grid" builders](analysis/cozy-builders-research.md).

Here are some reference images:

<img src="images/Town-to-city1.png" alt="Town to City reference 1" width="334">
<img src="images/Town-to-city2.png" alt="Town to City reference 2" width="625">
<img src="images/Town-to-city3.png" alt="Town to City reference 3" width="632">

## 3. From the References to My Version

| *Town to City* | Blueprint City |
|---|---|
| Golden-hour, warm sunlight | A cool pale sky, with the city as its own light source: lit windows, neon signs and street lamps |
| Terracotta roofs, pastel façades | Dark concrete, steel and glass |
| Plazas with fountains | A plaza round a Landmark tower, with shop fronts and a roundabout |
| Winding cobbled streets | A street network grown by wave function collapse, with stepped ground and sidewalks |
| Street lamps | Amber lamps in the homes, cyan in the core |
| Calm lake | A river valley that runs through the island |
| A village grows outward | The city is printed in order: ground, river, streets, buildings |
| A player builds | Rules build |
| Cozy | Dense and tall, a little lonely, but still beautiful |

## 4. How the City Is Made

Making is the heart of the project: watching one seed go from empty ground to a lived-in city. The timeline replays the stages in the order the city is generated.

1. **Ground.** Noise is shaped into a height field, snapped into terraces by slope, and cut by a river.
2. **Streets.** A plaza is placed by the river on the flattest ground. A street network grows outward from it by wave function collapse, and the ground is cut and filled to carry the streets.
3. **Districts and lots.** The land is zoned into a core, a commercial ring, megablocks, industrial areas, wealthy high ground and parks. Lots are cut along every street.
4. **Buildings.** Every lot grows a building: an archetype or a shape grammar, sized to the lot and weighted by its district. A Landmark tower stands at the plaza.
5. **Life.** People, pigeons, cats and traffic move in. Everyone has a home and a job, and garbage trucks carry the city's waste away.

The rules behind the stages:

- **Suitability:** the ground is scored by slope and distance to water, and the best place becomes the city's center.
- **Streets:** wave function collapse picks street tiles whose edges match, starting at the plaza, so the network is always one piece.
- **Zoning and height:** a district's height range, a density setting and a height map decide how tall each building may be. A slender rule keeps a building at most eight times its narrow side.
- **Lots:** every lot fronts a street, so every building has a door on a street. Small lots are merged or given up.
- **Needs:** people choose what to do by their needs, and every change of state is recorded with its reason.

## 5. Visual Language

- **Palette:** dark concrete and slate, a pale cool sky, cyan as the main neon, and magenta and amber as the secondary lights. The ground stays plain and gray, so that the buildings and their lights are what you see.
- **Light:** lit windows, signs and street lamps, with a soft glow (bloom) on the bright parts.
- **Form:** blocks stay visible at every scale. The buildings, plants, people, animals and vehicles all share the ground's cube grid and its grid lines, so the city reads as a model rather than a realistic render.
- **Framing:** looking down at the whole city as a tabletop object, with the cliff edges as the border of the diorama. A camera toolbar offers five views, from the overview to the street.

## 6. What Makes It Mine

- **Blueprint → city.** Every world starts as an empty plinth and is printed block by block, with a glowing front that spreads out from the plaza, into concrete, glass and neon. The project's two looks, the technical blueprint and the lit city, become one idea. This is where the working title comes from.
- **Nature versus city.** The terrain stays organic and quiet; the city is hard geometry and light. The contrast is the image.
- **Visible rules.** The debug view turns the city gray and shows the data under the mouse: a lot's district, area and height limit, a street's width, or what a person is doing. Every card ends with **why** the place is as it is. It explains the city and fits the technical tone.

## 7. Pillars

| Pillar | What it means |
|---|---|
| **Natural ground** | Terraces and a river from noise, built from 0.25 m voxels |
| **Rule-driven city** | Wave function collapse draws the streets, zoning sets the districts and the heights, and a grammar builds the buildings |
| **A city that is lived in** | People with needs, animals and traffic that react to one another, and a city that runs as a simulation |
| **Visible rules** | A build timeline and a debug view show how the city was made and why each place is as it is |
| **Voxel and neon look** | One cube grid for everything, with lit windows, signs and lamps |

## 8. How the Course Builds Towards It

Each week of the course is one layer of the final city.

| Course topic | Role in Blueprint City |
|---|---|
| [Week 1: Three.js basics](../site/src/weeks/week01-threejs-basics/README.md) | Materials and lights |
| [Week 2: Noise grid and hydraulic erosion](../site/src/weeks/week02-noise-grid/README.md) | The noise stack and shaping curves behind the terrain |
| [Week 3: Voxels and volumes](../site/src/weeks/week03-voxels-volumes/README.md) | The voxel world and greedy meshing |
| [Week 4: Shader Studio](../site/src/weeks/week04-shaders/README.md) | The voxel look, overlays and the build timeline |
| [Week 5: Scatter and paths](../site/src/weeks/week05-scatter-paths/README.md) | The river's spline path, and parks and props |
| Networks | Streets by wave function collapse, districts and lots: [Network](techniques/network.md) |
| Agents | People, animals, traffic and the waste simulation: [Agents](techniques/agents.md) |
| Building morphology | The building library and the shape grammar: [Building morphology](techniques/building-morphology.md) |
| Performance | Greedy meshing, merged buffers, Web Workers and instanced agents |

Each technique has its own page, with the code and the log entries behind it:

- [Terrain](techniques/terrain.md)
- [Network](techniques/network.md)
- [Building morphology](techniques/building-morphology.md)
- [Shader](techniques/shader.md)
- [Agents](techniques/agents.md)
- [Data and layers](techniques/data-and-layers.md)

## 9. Keywords

Voxel diorama, tabletop miniature, neon, lit windows, terraces, river valley, wave function collapse, districts, zoning, lots, shape grammar, building morphology, agents, needs, state machines, traffic, simulation, build timeline, debug view.
