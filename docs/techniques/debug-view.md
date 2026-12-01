# Technique: Debug view

[← Back to the main README](../../README.md)

Press **D**, or the magnifier on the camera toolbar, and the city turns gray in a wave that spreads
out from the plaza (0.6 s), so the only color left is the debug view's own. The left panel, which
holds only the Build settings the rest of the time, swaps to the layers: one **ground color** at a
time (districts, height limit, claims, suitability, waste, or agents), its legend, and
what is drawn on top. A cyan frame and a badge at the top say you are in it; D again leaves.

| The city as it is | In the debug view |
|---|---|
| ![The city as it is, in color](../../site/src/world/screenshots/2026-11-29-debug-before.webp) | ![The same view after pressing D: the city is gray and the layers are in the left panel](../../site/src/world/screenshots/2026-11-29-debug-gray.webp) |

**Point at the ground** and a card at the mouse says what it is (a lot, a main or side street, a
verge, the plaza, a park, the river, its bank or open ground) and reads the data under it, from
what the stages already made (nothing is looked up from the picture): a lot's district, area,
height limit and built height; a street's width; a park's benches, vending machines and
trees; the river's water level and depth. A ground color with something of its own to say
(Districts, Height, Suitability) shows that instead. Over a **building** the card reads its use,
storeys, height and limit, homes or jobs, who is inside and how full its bin is. Every card ends
with **why** the place is as it is (a lot too narrow for its height limit, ground too steep to
build on), and what it is about lights up in the city: the lot, the street, the river, the
building.

**Agents** colors the people, pigeons, cats and vehicles by what each is doing now (Moving, Using
or resting, Waiting, On a task, Alarmed), and they are the only color left in the gray city.
Point at one and the card says who it is, what it is doing and why, the same text the inspector
shows.

| Pointing at a building |
|---|
| ![A building in the debug view outlined with a dashed yellow box, its card reading its district, use, storeys, height and why it stopped there](../../site/src/world/screenshots/2026-11-29-debug-building-hover.webp) |

| Pointing at a lot: Districts | Pointing at a van: Agents |
|---|---|
| ![The Districts ground color with the buildings hidden: a lot outlined, its card reading its district, area and why](../../site/src/world/screenshots/2026-11-29-debug-districts-hover.webp) | ![At the street, a blue van with a card reading Driving and why](../../site/src/world/screenshots/2026-11-29-debug-agents-hover.webp) |

How it is built:

- [the plan](../plans/debug-view-plan.md)
- [the development log](../../site/src/world/README.md#2026-11-20-hover-reading-on-the-ground-debug-view-d1)
- [data and layers](data-and-layers.md)

