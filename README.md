# EMBERWING POST — 12 Sorties, 6 Airfields, 4 Aircraft, 96 Rings, 5 Weather Fronts

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/hn089350-gif/emberwing-post/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/hn089350-gif/emberwing-post/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Entered in the make.fun bounty [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

A complete, original flight game that plays offline in a desktop browser from
its own static files. No network requests, no external assets: every pixel is
drawn by the game's own canvas code, sound is synthesized with WebAudio.

## The game

You start with a **crude starter plane** — stub wings, no propeller, no
booster, a weak slingshot — that barely flies a kilometre. Every metre earns
coins; spend them in the hangar shop on real parts (left wing, right wing,
tail, propeller, rocket booster) and slingshot elasticity, fly farther,
unlock new terrain zones, and eventually complete full sorties: slingshot
launch, fire the booster, drop it, then glide — dive to trade altitude for
speed, pull up to climb — threading rings and coin pickups to a graded
landing. **Fly → earn coins → buy parts → fly farther.**

- **12 sorties** — mail runs, ring chains, canyon threading, night approach,
  storm front, coastal patrol, mountain pass, short-field, rain express,
  survey, dusk chain and a grand tour; each with its own route, weather,
  time of day, par time, reward and difficulty.
- **6 airfields** — Ember Bay, Kestrel Ridge, Palmgrove, Hollowmarket,
  Stormwatch and Duskfield, each with runway heading, length, surface,
  elevation and tower frequency.
- **4 aircraft** — Sparrow Mk II, Kestrel GT, Pelican Freighter and
  Nightjar X, with distinct speed, stall, agility, climb and fuel stats.
- **96 target rings** across the board, combo-scored.
- **5 weather fronts** — clear dawn, crosswind, rain, storm and night/fog,
  with wind, turbulence and distinct skies.
- **Progression loop** — coins from distance (+1 per 40 m), coin pickups
  (+5), rings (+2) and completion bonuses; five part slots (left wing,
  right wing, tail, propeller, booster) in Crude/Sport/Carbon/Ember/Aurora
  tiers (25/60/120/220 coins) plus slingshot levels (30/70/140/240) that
  visibly rebuild the aircraft and change lift, thrust, stability, boost
  and launch speed. Progress persists in localStorage when available.
- **5 distance-gated zones** — Emerald Grassland (0 m) → Lagoon Islands
  (1,800 m) → Ember Desert (3,800 m) → Snow Peaks (6,000 m) → Night Sky
  (8,500 m), named on the HUD, progress rail and minimap, with round-top
  trees, palms, cacti, snow pines and aurora as you push farther.
- **Systems** — flight model with stall/AoA, fuel planner with bingo warning,
  damage model, landing grader (BUTTER to CRASH), minimap chart, mission
  checklist, distance + progress tracking, chase and lit-cockpit cameras,
  debrief screen with full flight stats.

## Controls

| Input | Action |
| --- | --- |
| W/S or ↑/↓ | Pitch (dive / climb) |
| A/D or ←/→ | Roll and turn |
| Mouse | Steer |
| SPACE | Ignite rocket booster |
| Shift / Ctrl | Throttle up / down |
| G / F / B | Gear / flaps / brake |
| C | Camera: chase / cockpit |
| P or Esc | Pause |
| R | Restart sortie |
| Q / N | Mission board / next sortie |
| M | Sound on/off |
| H | Hangar / upgrade shop |

## How to play

Open `game/index.html` in a desktop browser (double-click the file), or run
the entrypoint and open the copy it writes:

```sh
node main.ts        # Node 22.18 or later; copies game/ to out/
# then open out/index.html
```

Demo frames used for the screenshots: `game/index.html?screen=flight`
(complete upgraded plane, booster burning, desert→snow), `?screen=title`
(mission board + parts shop), `?screen=hangar` (crude starter + upgrade
shop + zone roadmap), `?screen=complete` (settlement: distance, coins,
new record, confetti). `?screen=cockpit` also works.
