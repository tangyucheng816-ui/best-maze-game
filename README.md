[![Competition](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![Rank](https://make.fun/badge/best-maze-game-20261212-1200/tangyucheng816-ui/best-maze-game/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![Reward](https://make.fun/badge/best-maze-game-20261212-1200/tangyucheng816-ui/best-maze-game/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

# Lantern Maze — find the way out

An original maze game that plays offline in a desktop browser from static files
(`game/index.html`, no network requests). Your lantern only lights the cells near
you; the rest of the maze stays dark until you walk it. Collect all 3 lanterns
hidden in the maze, then reach the golden gate to get out.

## How to play

- Move with arrow keys / WASD, swipe, or the on-screen pad.
- The minimap fills in as you explore — explored percentage is shown in the HUD.
- Every run is timed and counted: time, steps, lanterns and map coverage.
- The exit gate stays dark until all 3 lanterns are lit.
- Hint draws a faint gold path to the nearest lantern (or the gate).
- Each level is a bigger maze with loops and choices, not a single corridor.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder with any static
file server. Hand-in:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library in `vendor/`.
