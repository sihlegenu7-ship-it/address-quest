# Address Quest

A top-down browser game about putting unmapped places on the map. Ride a bike around a procedurally generated South African town and complete 12 missions. Each one reveals a verified address for a place that never had one: a spaza shop, a farm, a clinic, a taxi route, a crèche and more.

**▶ Play it:** https://sihlegenu7-ship-it.github.io/address-quest/

![Address Quest gameplay: riding through Sizanani on the first mission](Address%20Quest-screenshot.png)

## How to play

| Control | Keyboard | Phone |
|---|---|---|
| Ride | Arrow keys or WASD | Drag anywhere on the map |
| Mission action (buy, install) | Space | Happens automatically when you arrive |
| Mission instructions | Click the mission bar | Tap the mission bar |
| Skip a clip | Space, Enter or Esc | Tap the clip |

Follow the arrow at the edge of the screen and use the minimap. The mission bar at the bottom stays small so it never covers your rider. It shows the full instructions for a few seconds when a mission starts, and you can tap it to read them again. Finish a mission under its target time to earn up to 3 stars. You can also set an overall timer on the start screen.

## Missions

1. **Spaza Shop**: collect 15 coins and buy something.
2. **Farm**: mow every patch of grass on the plot.
3. **Solar home**: collect 4 solar panels and install them.
4. **Clinic**: visit the flagged homes, then report back.
5. **Soccer Field**: ride through the corner flags in order.
6. **Taxi Rank**: pick up passengers at each stop in order, then return to the rank.
7. **Crèche**: collect the children and drop them off.
8. **Water Tank**: find hidden burst pipes. Puddles grow as you get closer.
9. **Community Hall**: ride every street in the block to count households.
10. **Church**: deliver food parcels, 3 at a time.
11. **Emergency call**: find a patient's home from a caller's description, against the clock. At the end, your search time is compared with a direct route.
12. **Verified tour**: revisit every place you mapped.

## Mission clips

When you finish a mission, a short animated clip (about 10 seconds) shows the activity being completed, then a pin drops on the place and its verified address card opens. For example, the shopkeeper hands over a loaf of bread, solar panels go up and the lights come on, the ball hits the back of the net, a worker fixes the burst pipe, or the ambulance reaches the patient's door. The mission timer pauses while a clip plays, and you can skip any clip.

## How it's built

- **One HTML file**: vanilla JavaScript and the Canvas 2D API, with no frameworks, libraries or build step.
- **Procedural maps**: every game uses a new seeded town (roads, houses, landmarks and mission targets), generated with a seeded PRNG (mulberry32).
- **Rendering**: the static world is pre-rendered to an off-screen canvas once, and only moving objects are redrawn each frame. The minimap and the off-screen direction arrows are drawn live.
- **Mission clips**: each clip is drawn in code on a canvas, with easing curves and timed keyframes, so there are no video or image files to download.
- **Pathfinding**: breadth-first search over the tile grid works out the "direct route" distance in the emergency mission.
- **Phone-friendly**: touch steering, automatic mission actions on touch screens, a compact mission bar, and a camera that keeps the rider clear of the interface.
- **Accessibility**: it's playable by keyboard and touch, respects `prefers-reduced-motion` (clips are skipped), and uses live regions for objective updates.
- **Link previews**: Open Graph tags give a picture card when the link is shared on WhatsApp, LinkedIn or Instagram.

## Run it locally

Open `index.html` in any modern browser. Nothing needs to be installed.

## Notes

All names, addresses and coordinates in the game are made up.

## License

[MIT](LICENSE)
