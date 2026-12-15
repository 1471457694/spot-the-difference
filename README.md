[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/1471457694/spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/1471457694/spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

# Spot the Difference — Cozy Worlds

A spot-the-difference game built for the make.fun "best spot the difference game" bounty.

## Play

Open `game/index.html` in a desktop browser (works offline, no build step), or serve locally:

```sh
node serve.ts   # then open http://localhost:8080
```

Find every difference between the two pictures. Three hand-drawn canvas scenes
(Garden, Cozy Room, Night Sky) with 5–7 differences each.

- **Mouse:** click a spot that looks different
- **Keyboard:** arrow keys move the crosshair, Enter/Space selects, H = hint, R = restart
- Wrong clicks cost 5 points; hints cost 10; finishing fast earns a time bonus

## Entry build

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library (`vendor/makefun-game.ts`,
copied unmodified from the bounty kit).

## License

MIT — see `LICENSE`. The vendored `vendor/makefun-game.ts` is make.fun's
library, copied byte-for-byte from the official kit.
