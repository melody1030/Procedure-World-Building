# Technique: Agents

[← Back to the main README](../../README.md) 

Once the city is built, it is lived in: **people, pigeons, cats and vehicles**, each driven by a
different agent model from Class 08, and each reacting to the others and to the city around them.
Since Class 09 the city also runs as a simulation: everyone lives in one building and works in
another, and their waste is carried through the streets by garbage trucks.
The simulation is pure TypeScript (no three.js); the renderer draws everything with a few
instanced meshes, and a step of the whole simulation takes about 2 ms.

## Who does what

```mermaid
flowchart LR
  subgraph People["People: needs + state machine"]
    needs[Needs grow over time<br/>thirst<br/>rest<br/>company<br/>home] --> decide{Most basic need due?}
    decide -- thirst --> drink[Walk to a vending machine]
    decide -- rest --> bench[Walk to a bench, sit]
    decide -- company --> chat[Gather at the plaza or a fountain]
    decide -- home --> mode{How?}
    mode -- door --> door[Walk into a door]
    mode -- bus --> wait[Wait at a shelter, board the bus]
    mode -- taxi --> hail[Hail a taxi at the curb]
    decide -- none --> stroll[Stroll]
  end
  subgraph Animals
    pigeons[Pigeons: boids<br/>flock, roost, take off]
    cats[Cats: cone of vision<br/>stalk, sprint at pigeons]
  end
  subgraph Traffic
    cars[Cars and vans<br/>random turns]
    taxis[Taxis<br/>dispatched to fares]
    buses[Buses<br/>loop routes, stop at shelters]
    trucks[Garbage trucks<br/>bin rounds]
  end
  People <-->|yield, wait at the curb,<br/>step aside| Traffic
  People -->|scare| pigeons
  People -->|scare| cats
  cats -->|hunt| pigeons
  Traffic -->|scare| pigeons
  People -->|fill the bins| trucks
```

| Agent | Model | Code |
|---|---|---|
| People | Needs (Maslow order, as in *The Sims*) choosing a goal; a small state machine carrying it out; **flow fields** (one Dijkstra search per goal, shared by everyone) to walk there; separation and keep-right steering so no one walks into a wall, a prop or another person | [`life/agents.ts`](../../site/src/world/life/agents.ts)<br>[`life/walk.ts`](../../site/src/world/life/walk.ts) |
| Pigeons | Reynolds' **boids** (separation, alignment, cohesion), circling their roost and landing when it is quiet | [`life/agents.ts`](../../site/src/world/life/agents.ts) |
| Cats | Predator with a **cone of vision** and line of sight; stalks slowly, then sprints | [`life/agents.ts`](../../site/src/world/life/agents.ts) |
| Vehicles | **Intelligent Driver Model** for following, junction reservations for turns, shortest paths for taxis, buses and garbage trucks | [`life/traffic.ts`](../../site/src/world/life/traffic.ts) |
| Homes, jobs, waste | Roles from the districts, door groups; bins filled by who is inside, the trucks' rounds | [`life/city.ts`](../../site/src/world/life/city.ts)<br>[`life/waste.ts`](../../site/src/world/life/waste.ts) |

## State machines

All the machines at a glance:

![Blueprint City: agent behavior and state machines. People choose by need and follow a daily cycle; pigeons, cats, cars, taxis, buses and garbage trucks each have their own machine, and they react to one another](../images/agent-behavior.svg)

Then one at a time:

Each agent is a **finite state machine**: a box is a state, an arrow is a transition, and its
label is the condition that fires it. Every transition records why it fired, so clicking an agent
shows its state and the reason it is in it.

### A person

Needs pick the goal; the machine carries it out. "Home" is the one need with a choice of ways:
a door, a bus or a taxi. This whole machine is the **Out** state of a person's cycle (below).

```mermaid
stateDiagram-v2
  direction LR
  state "Stroll" as Stroll
  state "Walk to goal" as Walk
  state "Use: bench, vending, chat" as Use
  state "Wait at a shelter or curb" as Wait
  state "Ride a bus or taxi" as Ride
  state "Away indoors" as Away
  [*] --> Stroll
  Stroll --> Walk : a need is due
  Walk --> Use : arrived
  Use --> Stroll : need met
  Walk --> Away : home need, at a door
  Walk --> Wait : home need, by bus or taxi
  Wait --> Ride : it came
  Wait --> Walk : waited too long
  Ride --> Walk : got off
  Away --> Stroll : someone comes out of a door
```

### A cat and a pigeon

Some transitions are fired by **another agent**: a pigeon in the cat's cone of vision starts a
hunt, a person walking by puts the cat to flight from any state, and a person, a vehicle or a
sprinting cat startles a pigeon, whose alarm spreads to its flock.

```mermaid
stateDiagram-v2
  direction LR
  state "Prowl" as Prowl
  state "Hunt" as Hunt {
    direction LR
    state "Stalk" as Stalk
    state "Sprint" as Sprint
    [*] --> Stalk
    Stalk --> Sprint : close enough
  }
  state "Rest" as Rest
  state "Flee" as Flee
  [*] --> Prowl
  Prowl --> Hunt : sees a pigeon (pigeon)
  Prowl --> Rest : sat down
  Hunt --> Rest : it flew off, or lost sight of it
  Rest --> Prowl : rested
  Prowl --> Flee : a person comes by (person)
  Hunt --> Flee : a person comes by (person)
  Rest --> Flee : a person comes by (person)
  Flee --> Rest : safe again
```

```mermaid
stateDiagram-v2
  direction LR
  state "Ground: peck, hop" as Ground
  state "Fly: boids over the roost" as Fly
  state "Land" as Land
  [*] --> Ground
  Ground --> Fly : startled (person, vehicle, cat, or its flock)
  Fly --> Land : quiet again
  Land --> Ground : landed
```

### A person's cycle

A layer above the needs, with no clock (Class 09, assignment 2). Each person goes round home, the
commute and work on stays of their own (home 60–150 s, a shift of 75–150 s), starting at a random
point, so the city is busy in every part of the loop at once. Homes are megablock and wealthy
lots; jobs are core, commercial and industrial lots, with the home near the job. The commute and
the way home use the ways of getting about above: on foot, by bus or by taxi.

```mermaid
stateDiagram-v2
  direction LR
  state "At home" as AtHome
  state "Commute: walk, bus, taxi" as Commute
  state "Working" as Working
  state "Out: the needs machine" as Out
  state "Going home" as Home
  [*] --> AtHome
  AtHome --> Commute : after the stay at home
  Commute --> Working : at the work door
  Working --> Out : a break, or the shift is over
  Out --> Commute : after the break
  Out --> Home : after a stop or two, or the home need is due
  Home --> AtHome : at the home door
```

### A garbage truck

A vehicle that carries the city's waste. It waits in the depot, off the road, until a bin on its
side of the city is past half; empties the fullest bins one by one; and unloads at the
incinerator (the tallest industrial building, or the building farthest from the plaza where there
is no industry).

```mermaid
stateDiagram-v2
  direction LR
  state "Depot" as Depot
  state "Drive to a bin" as Drive
  state "Collect" as Collect
  state "To the incinerator" as Haul
  state "Unload" as Unload
  [*] --> Depot
  Depot --> Drive : a bin past half
  Drive --> Collect : at the bin
  Collect --> Drive : next bin
  Collect --> Haul : truck full, or no bin past half
  Haul --> Unload : arrived
  Unload --> Drive : bins left
  Unload --> Depot : all done
```

## The waste flow

As in Stone Librande's SimCity diagrams (Class 09), the resource flows from where it is made,
through what carries it, to where it is used, and fails in a way you can see:

```mermaid
flowchart LR
  people[People inside<br/>homes, offices, shops] -->|fill| bins[Bins<br/>one per door group]
  bins -->|past half| trucks[Garbage trucks]
  trucks -->|haul| burn[Incinerator]
  bins -.->|full for 90 s| piles[Piles on the sidewalk]
  piles -.->|draw| pigeons[A flock of pigeons]
  trucks -.->|clear| piles
```

**Layers → Ground color → Waste** tints every building by the bin it shares with its neighbors,
green (empty) through yellow to red (full). Clicking any agent draws **the path it means to
take** (`life/ahead.ts`): a person down the field they walk, a vehicle along its planned segments
to its halt, a cat at its pigeon, a pigeon to its roost.

## How people and vehicles share the streets

- A vehicle brakes for anyone its **body** would pass over in the next few voxels, so it stops
  for someone crossing even on a tight turn.
- Someone about to step off the curb **waits for a gap**, then crosses faster.
- People **walk round** vehicles and **step out of the way** of one beside them; a vehicle kept
  waiting creeps on at walking pace and people make way.
- Going home, on a long trip, six in ten take the **bus** if one goes their way (they wait at a
  shelter while a bus is coming, walk to the lit door and get on; a bus halts at every stop of its
  route it comes to) and a tenth **hail a taxi**, only while a taxi is free for them (the free taxi with the
  shortest drive comes to the curb, and a free taxi about to pass someone hailing stops for them;
  with a taxi on its way, they wait for it). Riders get off elsewhere and walk on from there.

## How it looks

| People in a park, pigeons taking off | A bus at its shelter |
|---|---|
| ![Inhabitants](../../site/src/world/screenshots/2026-10-27-inhabitants.webp) | ![Bus stop](../../site/src/world/screenshots/2026-10-28-bus-stop.webp) |

| A taxi at the curb for its fare | Traffic on a stepped street |
|---|---|
| ![Taxi pickup](../../site/src/world/screenshots/2026-10-28-taxi-pickup.webp) | ![Street traffic](../../site/src/world/screenshots/2026-10-28-street-traffic.webp) |

| A bus and the line of its way ahead | The Waste ground color |
|---|---|
| ![Bus and its way ahead](../../site/src/world/screenshots/2026-11-18-bus-path.webp) | ![Waste tint](../../site/src/world/screenshots/2026-11-17-waste-tint.webp) |

## Challenges and learnings

Every number below comes from running the simulation headless or in the page for a few simulated
minutes on seeds such as `blueprint`, `neon7` and `harbor`. The plaza roundabout and the missing
bus routes are in [Network](network.md#7-the-plaza-as-a-roundabout).

### 1. Walking by flow fields

With 420 people, a path search for each person would be too slow. Instead, one search from every
place of a kind (all benches, all vending machines, all doors, the meeting places and eight far
stroll points) gives every column its distance, and walkers go downhill in it. Sidewalks, the plaza
and park paths are cheap, roads cost more (crossed, not walked down), and open ground costs more
still. The fields are worked out a slice at a time (3 ms a frame), so the page never stalls. A step
of the whole simulation takes 1.3 to 1.8 ms headless.

### 2. People drawn too big

People were drawn at 1.66 m, but the streets are 3.5 m wide and the cars are 1.4 m-wide kei cars.
Beside the vehicles the people looked too big, and from a distance they looked like sticks. They are
now about 1.3 m tall, a little chunky with a big head, so that a head reaches a car's roof and they
still read as people from far off. Only the drawing changed; the paths, bodies and speeds did not.

### 3. One state with 13 values

A person's state was a single field with 13 values (stroll, go, approach, seat, sit, rise, drink,
chat, wait, hail, board, ride, gone). It mixed up three things: what they want, what they are doing
and how they are moving. Being stuck or waiting at the curb were not states at all, and could only
be found by reading the code. I split it into three layers, after the way games do it:

| Layer | After | Values |
|---|---|---|
| **Goal**: why | Reynolds' action selection; The Sims' needs | the need (thirst, rest, social, home) |
| **Activity**: what, the one state machine | F.E.A.R.'s "Three States and a Plan" | `walk`, `use`, `ride`, `away` |
| **Motion**: how, reported only | Reynolds' steering | `walk`, `step`, `wait-to-cross`, `squeeze`, `wander`, `make-way`, `stand` |

Every change of activity goes through one place and records why ("tired", "no bus came: walking
home"). Over ten simulated minutes with 420 people, the new machine behaved as the old one did (on
`blueprint`, 375 walking before and after, 9 and 8 seated, 22 and 26 boardings). The reasons then
showed something the old states hid: of about 1,000 times that someone went to rest, only 114 found
a free seat.

![The inspector card for Person 219: the activity Off to work, the motion Walking (standing), the reason in quotes and for how long, and their home and job](../../site/src/world/screenshots/2026-11-30-inspector-person.webp)

*The inspector on a person: the activity (Off to work), the motion (Walking, standing), the reason from the state machine and for how long, and their home and job.*

### 4. Empty benches and no drinks

Over 300 s on `blueprint`, 34 people sat down and none used a vending machine. There were three
causes:

- **No machines were placed.** A machine's pad was 1.2 m square, 2 columns from the path, so it
  always reached onto the path and was never placed. It now uses the shape of a bench's niche.
- **The break ran out on the way.** A break is 30 s, and the nearest bench is often farther than
  that. The walk there no longer counts for its first 60 s.
- **One full bench sent people away.** People now walk on to the nearest bench with a free seat
  within 12 m.

After the change, 74 people sat down and 92 bought a drink. On `neon7`, people giving up because
every seat was taken fell from 71 to 29.

### 5. Taxis that nobody could catch

On `blueprint`, only 3 of 27 people who hailed a taxi got a ride, and empty taxis drove past them.
Eight taxis made 3 to 5 trips a minute against about 13 hails, people gave up after 25 s even when a
taxi was coming, a taxi only went to the fare it was sent to, and the nearest taxi was chosen in a
straight line rather than by the road. The fixes: only take a taxi while more are free than fares
waiting, wait up to 90 s longer for a taxi on its way, let a free taxi stop for anyone hailing on
its lane, choose the taxi with the shortest drive, and keep taxis on the main part of the road
graph. With 14 taxis, 18 of 23 hails got a ride. That crowded the streets, so the fleet is 10 taxis,
with 9 rides in 300 s and 1 hail given up.

### 6. Buses that nobody rode

On `blueprint`, 14 people set off for a bus in 300 s and none got on: each waited 30 s and walked
on. Buses drove past stops because they halted in a fixed order, but the way from one stop to the
next often runs along another stop's lane. A route's lap takes about 10 minutes, so with 2 buses a
bus came every 5 minutes. Now a bus halts at the first of its stops that it comes to, there are 4
buses a route, and someone at a shelter keeps waiting while a bus is within about 2 minutes of
driving. In 300 s, 58 people got on a bus on `neon7` and 20 on `blueprint`. Letting more people
choose the bus on long trips raised that to 124 and 36.

### 7. Buses stuck at busy corners

A bus turning at a junction full of people could sit there for minutes, edging forward. Kept
waiting, it crept on at walking pace, so the people at the curb stepped out in front of it, and
every time its bumper was clear for a moment it counted as moving again, so its wait never reached
the tow. The fixes: a waiting vehicle edges only while someone is at its bumper, people let it
through, people in front of it step aside, and a route pays 100 m to turn round. Vehicle-seconds
spent crawling (under 5 m in 40 s) over five minutes fell from 486 to 112 on `blueprint` and from
1,363 to 129 on `neon7`. Over ten minutes, the route cost brought `blueprint` from 634 to 309. On
`harbor`, whose network is three streets between the same two junctions, it got worse (1,004 to
1,417), because without turning round every bus has to cross its one busy junction.

### 8. Testing the garbage simulation by removing the trucks

To check that the waste loop works, I ran `blueprint` three ways. With the trucks running for
fifteen minutes, no bin spilled, and the trucks burned about nine bins' worth. With the trucks taken
away, the first pile spilled after about four minutes, there were six by the end, and flocks of
pigeons had gathered on four of them. With the trucks back, the piles were cleared in about six
minutes. A step of the whole simulation stayed at a median of 0.8 ms (at most 1.4 ms).

### 9. Showing where an agent is going

Clicking an agent draws the way it means to go. The first try drew a trail of dots where the agent
had been, 120 m long for every vehicle. The second drew dots ahead, but they slid along with the
agent and looked like loose voxels. The version that reads best is a thin line ahead, half as long
for a vehicle, as a flat strip a little off the ground, because a one-pixel line read too dark on the
paving. Nothing is kept between frames; the path is worked out for the one selected agent.

| A bus and the line of its way ahead | A person on the way to work |
|---|---|
| ![A bus turning a corner, the blue line of its way ahead](../../site/src/world/screenshots/2026-11-18-bus-path.webp) | ![A person on the way to work, the blue line of the way ahead along the sidewalk](../../site/src/world/screenshots/2026-11-18-person-path.webp) |

### 10. Too many pigeons

There were 150 pigeons shared among the flocks, about 25 a flock on `blueprint`. Now there are 60,
about 10 a flock. Over ten simulated minutes, a cat set off a pigeon's flock 238 times and people 221
times; the cats sprinted 79 times and missed every time, as they are meant to.

## In the development log

- [Inhabitants (agents, after Class 08)](../../site/src/world/README.md#2026-10-27-inhabitants-agents-after-class-08)
- [Traffic: cars, vans, taxis and buses](../../site/src/world/README.md#2026-10-28-traffic-cars-vans-taxis-and-buses-and-how-people-live-with-them)
- [The city as a simulation: homes, jobs and waste](../../site/src/world/README.md#2026-11-17-the-city-as-a-simulation-homes-jobs-and-waste)
- Feedback that asked for it: [Week 6 feedback](../analysis/week06-feedback.md), which asked to show how inhabitants and vehicles interact with the city

## References

**In this project**

- [Distributions, paths and vector fields (class notes)](../notes/distribution-and-paths-notes.md): vector fields and particles
- [Week 5: Scatter and paths](../../site/src/weeks/week05-scatter-paths/README.md)
- [City simulation plan](../plans/city-simulation-plan.md)
- [Ancient city simulation](../analysis/ancient-city-simulation-research.md): agent-based models of cities
- [Week 6 feedback](../analysis/week06-feedback.md)

**Outside**

- [Boids](https://www.red3d.com/cwr/boids/) and [Steering behaviors for autonomous characters](https://www.red3d.com/cwr/steer/gdc99/) (Craig Reynolds): the pigeons' flocking, and the steering that keeps people apart
- [Three States and a Plan: the A.I. of F.E.A.R.](https://gdcvault.com/play/1013394/Three-States-and-a-Plan) (Jeff Orkin, GDC 2006): the small state machine of Goto, Animate and use
- [Intelligent driver model](https://en.wikipedia.org/wiki/Intelligent_driver_model) (Wikipedia): how vehicles follow the one ahead
- *The Sims* (Maxis): needs that choose what a person does, and smart objects that say how they are used
