# Lantern of the Sunken Vault

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/fadil286/lantern-vault/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/fadil286/lantern-vault/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

A lantern-lit maze escape: three depths, three Sun Keys each, patrolling Wardens, a map that fills as you explore, and every run timed and step-counted.

Find the three Sun Keys on each depth to wake the exit gate. WASD/arrows or click a corridor to walk (BFS pathfinding), Shift to sprint (loud — Wardens hear it), Space for a lantern flare that reveals the map (+3s), H-style gold-thread hint button (−5s). Wardens patrol and chase on sight; being caught costs 10 seconds and returns you to the steps. Gems, seeded mazes with braided loops, fog-of-war, WebAudio chimes, and a persistent best escape time.

## Play

Open `game/index.html` in a desktop browser. No network, no dependencies,
keyboard and mouse. Screenshots in `screenshots/` are real renders of the
game's own code.

## Entry program

`node main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes `dossier.json` via the vendored make.fun library. Locally:
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

MIT licensed. An original game, built for the make.fun bounty above.
