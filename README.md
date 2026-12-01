![Blueprint City: from empty ground to streets and lots, to the finished city, to people and traffic](docs/images/banner.png)

# Blueprint City

> **From empty ground to a working city: built layer by layer, then brought to life by people and traffic.**

A procedural voxel city for **Procedural World Building**. Every island is grown from a seed by
rules, not by hand: the ground is printed, the streets are paved outward from a plaza, the
buildings rise storey by storey, and then people, pigeons, cats and traffic move in.

This repository is also my **study notebook** for the course: each area of research has its own
page, with the techniques I studied, screenshots of the result and links to the notes behind it.

- **[Live site](https://procedural-worlds-d79be.web.app/world)** (try `/world?seed=blueprint`)
- **[Concept](docs/concept.md)**
- **[All documentation](docs/README.md)**
- **[Development log](site/src/world/README.md)**

## Contents

1. [Concept](#concept)
2. [Research areas](#research-areas)
   - [Terrain](#terrain)
   - [Network](#network-streets-districts-and-lots)
   - [Building morphology](#building-morphology)
   - [Shader](#shader)
   - [Agents and simulation](#agents-and-simulation)
   - [Data, layers and the debug view](#data-layers-and-the-debug-view)
   - [References](#references-and-analysis)
3. [Progress](#progress)
4. [Foundations: studios, class notes and tutorials](#foundations-studios-class-notes-and-tutorials)
5. [Getting started](#getting-started)
6. [Repository structure](#repository-structure)
7. [Firebase](#firebase)

---

## Concept

Blueprint City takes the miniature voxel-diorama look of *Town to City* and turns it toward a
neon cyberpunk night. It is a compact, terraced island city of dark concrete, lit windows and
signs, where the interest is in **watching the rules work**: the timeline replays the whole city
being made, and once it is finished, it is lived in.

```mermaid
flowchart LR
  A([Seed]) --> B[Empty ground<br/>noise<br/>terraces<br/>river]
  B --> C[Streets and lots<br/>WFC network<br/>districts<br/>zoning]
  C --> D[Buildings<br/>archetypes sized to their lots]
  D --> E[Life<br/>people<br/>animals<br/>traffic]
```

The full concept, the references and the growth idea are in **[docs/concept.md](docs/concept.md)**.

---

## Research areas

Each area has its own page with a diagram, screenshots, the code it lives in and the log entries
behind it. The "Built on" line lists the class work and research that each one grew from.

How they fit together, in the order the city is made (the data behind each box, its scales, its
layers and what the agents do on them, are in [Data and layers](docs/techniques/data-and-layers.md)):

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

### Terrain

<img src="site/src/world/screenshots/2026-10-28-smoothed-blocks.webp" alt="Terrain: blocks smoothed between the streets, lots graded flat" width="420">

Noise, slope-scaled terraces and a river on 0.25 m voxels (928 × 928 columns). The streets cut and
fill the ground, the blocks between them are smoothed, and every lot is graded flat.

**Technique page:** **[Terrain](docs/techniques/terrain.md)**

**Built on:**

- [noise notes](docs/notes/noise-and-maps-notes.md)
- [Week 2](site/src/weeks/week02-noise-grid/README.md)
- [Week 3](site/src/weeks/week03-voxels-volumes/README.md)
- [terrain plan](docs/plans/terrain-plan.md)

### Network: streets, districts and lots

<img src="site/src/world/screenshots/2026-10-09-wfc-streets-districts.webp" alt="Streets by wave function collapse, with districts" width="420">

A street network by wave function collapse, districts and lots zoned along it, and the walking
and lane graphs the agents move on.

**Technique page:** **[Network](docs/techniques/network.md)**

**Built on:**

- [paths notes](docs/notes/distribution-and-paths-notes.md)
- [Week 5](site/src/weeks/week05-scatter-paths/README.md)
- [town plan](docs/plans/town-plan.md)
- [Town to City analysis](docs/analysis/town-to-city-mechanics.md)

### Building morphology

<img src="site/src/world/screenshots/2026-10-13-building-library.webp" alt="The building library: eleven cyberpunk archetypes" width="420">

Eleven archetypes built from reusable parts and sized to their lots, and a shape grammar
(`/grammar`) that derives a building rule by rule. Its Simulation page grows one on every lot,
with a map setting the height.

**Technique page:** **[Building morphology](docs/techniques/building-morphology.md)**

**Built on:**

- [building grammar plan](docs/plans/building-grammar-plan.md)
- [grammar city plan](docs/plans/grammar-city-plan.md)
- [building library notes](site/src/world/buildings/README.md)

### Shader

<img src="site/src/world/screenshots/2026-10-27-concrete-build.webp" alt="The terrain printed as concrete by the build timeline" width="420">

The voxel look on merged faces, data-texture overlays and the build timeline: terrain printed,
streets paved and buildings raised storey by storey, with nothing rebuilt per frame.

**Technique page:** **[Shader](docs/techniques/shader.md)**

**Built on:**

- [shader notes](docs/notes/shaders-notes.md)
- [Week 4](site/src/weeks/week04-shaders/README.md)
- [shader studio plan](docs/plans/shader-studio-plan.md)
- [voxel look plan](docs/plans/voxel-look-plan.md)

### Agents and simulation

<img src="site/src/world/screenshots/2026-10-27-inhabitants.webp" alt="People in a park, pigeons taking off" width="420">

People driven by needs on flow fields, boid pigeons, cats with a cone of vision, and traffic that
yields to people, stops at shelters and picks up fares. The city also runs as a simulation, with
homes, jobs and garbage trucks.

What the agents do and choose, each as a state machine:

![Blueprint City: agent behavior and state machines. People choose by need and follow a daily cycle; pigeons, cats, cars, taxis, buses and garbage trucks each have their own machine, and they react to one another](docs/images/agent-behavior.svg)

**Technique page:** **[Agents](docs/techniques/agents.md)**

**Built on:**

- [ancient city simulation research](docs/analysis/ancient-city-simulation-research.md)
- [Week 6 feedback](docs/analysis/week06-feedback.md)
- [city simulation plan](docs/plans/city-simulation-plan.md)

### Data, layers and the debug view

<img src="site/src/world/screenshots/2026-11-29-debug-gray.webp" alt="The debug view: the city turns gray and the layers are in the left panel" width="420">

The scales the data lives at, the layer each stage adds, and what every agent reads. Press **D**
in the city to turn it gray and see the data under the mouse, and why each place is as it is.

**Technique pages:** **[Data and layers](docs/techniques/data-and-layers.md)** and **[Debug view](docs/techniques/debug-view.md)**

**Built on:**

- [debug view plan](docs/plans/debug-view-plan.md)
- [Week 9 feedback](docs/analysis/week09-feedback.md)

### References and analysis

How other cities and games solve the same problems, and what I took from them:

- [Town to City: building and terrain mechanics](docs/analysis/town-to-city-mechanics.md)
- [Cozy "off-grid" builders](docs/analysis/cozy-builders-research.md): Townscaper, Town to City and Tiny Glade
- [Ancient city simulation](docs/analysis/ancient-city-simulation-research.md)

---

## Progress

The city was built in layers over about two months: a first version, then a restart on 0.25 m
voxels, then streets, buildings, people, traffic, a building grammar and a debug view.

| Date | Milestone |
|---|---|
| 2026-10-07 | **Version 1, then a restart**, rebuilt on 0.25 m voxels |
| 2026-10-09 | **Streets by wave function collapse**, districts and lots |
| 2026-10-14 | **The build timeline** replays the city in the order it is made |
| 2026-10-27/28 | **Inhabitants and traffic**: people, pigeons, cats, cars, taxis and buses |
| 2026-11-16 | **The building grammar** on the city's lots |
| 2026-11-17 | **The city as a simulation**: homes, jobs and garbage |
| 2026-11-20/22 | **The debug view** (key D) |

The full milestone table with screenshots is in **[docs/progress.md](docs/progress.md)**, and the
dated log with every decision is in the **[development log](site/src/world/README.md)**.

---

## Foundations: studios, class notes and tutorials

The city is built on the weekly studios. Each is its own tab on the site, with a README study
notebook in its folder.

| Week | Studio | Feeds into |
|---|---|---|
| 1 | [Three.js Basics](site/src/weeks/week01-threejs-basics/README.md) | Materials and lights |
| 2 | [Noise Grid and Hydraulic Erosion](site/src/weeks/week02-noise-grid/README.md) | Terrain |
| 3 | [Voxels and Volumes](site/src/weeks/week03-voxels-volumes/README.md) | The voxel world and meshing |
| 4 | [Shader Studio](site/src/weeks/week04-shaders/README.md) | Shader |
| 5 | [Scatter and Paths](site/src/weeks/week05-scatter-paths/README.md) | River and street paths |

Class notes:

- [Noise and maps](docs/notes/noise-and-maps-notes.md)
- [Shaders](docs/notes/shaders-notes.md)
- [Distributions, paths and vector fields](docs/notes/distribution-and-paths-notes.md)

Tutorials and the course's shared materials: [docs/course.md](docs/course.md).

---

## Getting started

```bash
cd site
npm install
npm run dev
```

Then open the printed `localhost` URL and go to `/world`. New weekly studios are added as a folder
under `site/src/weeks/` registered in [`site/src/weeks/registry.ts`](site/src/weeks/registry.ts).

## Repository structure

```text
Procedure-World-Building/
├── README.md                ← you are here
├── docs/
│   ├── README.md            ← index of all documentation
│   ├── concept.md           ← the project concept
│   ├── progress.md          ← milestones with screenshots
│   ├── course.md            ← studios, class notes and tutorials
│   ├── firebase.md          ← accounts and saved configurations
│   ├── techniques/          ← one page per technique
│   ├── analysis/            ← research and feedback
│   ├── plans/               ← build plans
│   ├── notes/               ← class notes
│   ├── tutorial/            ← setup guides
│   └── images/              ← banner and reference images
└── site/                    ← the React + TypeScript + Three.js site
    ├── STYLE_GUIDE.md       ← shared visual style
    └── src/
        ├── components/      ← UI shared by all pages
        ├── world/           ← Blueprint City (route /world) and its development log
        │   ├── terrain/     ← one file per pipeline stage
        │   ├── buildings/   ← the building library (/buildings) and grammar (/grammar)
        │   ├── city/        ← parks and building placement
        │   ├── life/        ← people, animals and traffic
        │   ├── render/      ← three.js view and shaders
        │   └── screenshots/
        └── weeks/           ← one folder per weekly studio
```

## Firebase

The live site uses Firebase for sign-in (Google), per-user saved configurations (Firestore) and
hosting. Details and the security rules: **[docs/firebase.md](docs/firebase.md)**.
