# EMBERWING POST — 21 Rings, 5 Canyon Zones, 20 Refits, Combo Chains

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/hn089350-gif/emberwing-post/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/hn089350-gif/emberwing-post/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Entered in the make.fun bounty [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

A cartoon 3D canyon flight game that plays offline in a desktop browser from
its own static files. Three.js and all 3D models are bundled locally under
`game/` — no network requests at runtime.

## The game

Fly the curved canyon mail route: the centreline bends left and right, the
camera yaws and rolls with the curve, and rocks, bonsai trees, vine arches,
palms, towers and ships stream past on both sides. Thread **21 glowing
rings**, chain combos, collect coins, cross the finish gate, read your
graded flight report, then spend coins in the airfield hangar and fly again
faster. Every run re-seeds the canyon layout, curve, rings and coins.

- **21 rings** with next-ring distance tag, combo chains and score
- **5 canyon zones** — Lagoon Gate, Bonsai Cliffs, Vine Arches, Sunken
  Columns, Ember Reach
- **20 refits** — propeller, wings, engine, boost tank and magnet coil,
  4 levels each; every level changes both performance and the plane's look
  (bigger props, longer wings, exhaust flames, growing tank, glowing coil)
- **Flight report** — star rating, grade (S Canyon Ace to C Rookie Runner),
  rings / coins / best combo / time breakdown
- **HUD** — ALT (feet), SPD (knots), HDG (heading) gauges, mission card,
  fuel/boost bar, refit + combo panel, route minimap, progress bar
- **Open-source 3D models** — red biplane by Poly by Google (CC BY 3.0),
  Kenney Pirate Kit and Nature Kit scenery (CC0); see `ASSETS.md`

## Controls

| Input | Action |
| --- | --- |
| Mouse | Steer |
| W/S or ↑/↓ | Climb / descend |
| A/D or ←/→ | Bank left / right |
| Hold mouse or SPACE | Boost |

## How to play

Open `game/index.html` in a desktop browser, or run the entrypoint:

```sh
node main.ts        # Node 22.18 or later; copies game/ to out/
# then open out/index.html
```

Demo frames used for the screenshots: `game/index.html?shot=flight`,
`?shot=title`, `?shot=shop`.
