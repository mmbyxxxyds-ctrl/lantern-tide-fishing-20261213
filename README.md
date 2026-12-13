# Lantern Tide — One Cast at Dusk

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/mmbyxxxyds-ctrl/lantern-tide-fishing-20261213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/mmbyxxxyds-ctrl/lantern-tide-fishing-20261213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Built for make.fun's [“Make the best fishing game” bounty](https://make.fun/bounty/best-fishing-game-20261213-1200).

A tiny original fishing game about a lantern-keeper, a wooden dock, and the
hour when the water turns gold and then indigo. Floating lanterns draw fish
up from three depths; the later (and darker) it gets, the stranger the fish.

## How to play

Open `game/index.html` in any desktop browser. No network, no build step.

- **Hold SPACE / mouse** to charge a cast, **release** to throw. The dotted
  arc shows where the bobber will land — far water holds stranger fish.
- **1 / 2 / 3** (or ←/→, or click the pills) chooses bait depth:
  SHALLOW, LANTERN, or DEEP. Species live at their own depth.
- Nibbles are lies. When the **!** pops, press **SPACE / click** instantly.
- **Reeling:** hold to reel, ease off when line tension enters the red.
  Fish surge; a panicked straight hold snaps the line.
- **B** opens the Lantern Shop (Glow Bait, Braided Line, Bright Lantern).
- **L** opens the fish log （灯潮图鉴） — 8 species to discover.
- **M** mutes the synthesised sound.

Each day runs 18:00–22:00. Complete the day's order for bonus coins, sell
your catch automatically, upgrade your gear, and chase the rare ones:
the Lantern Koi, the Deep Lanternfish, and the almost-invisible Glass Eel.
Weather changes daily; soft rain wakes the shallow fish.

## Tech

Single-file HTML5 canvas game, all art drawn in code, all sound synthesised
with WebAudio. `main.ts` (Node 22+, standard library only) copies `game/`
and `screenshots/` to the output directory and writes `dossier.json` via
the vendored `vendor/makefun-game.ts`.

MIT licensed. All names, art, and code are original.
