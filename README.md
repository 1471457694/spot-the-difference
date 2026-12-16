[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/1471457694/spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/1471457694/spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

# Spot the Difference — Cozy Worlds Deluxe

A spot-the-difference game built for the make.fun "best spot the difference game" bounty.

## Play

Open `game/index.html` in a desktop browser (works offline, no build step), or serve locally:

```sh
node serve.ts   # then open http://localhost:8080
```

Find every difference between the two pictures. Eight hand-drawn animated
canvas worlds ordered by rising difficulty (Winter Cabin, Seaside, Autumn
Park, Garden, Night Camp, Space Voyage, Market Street, Cozy Room) with
5–10 differences each — colour swaps, moved characters, missing objects,
day/night flips and subtle shade changes in later levels. Click tolerance
tightens as levels progress.

- **Mouse:** click a spot that looks different (either picture works)
- **Keyboard:** arrow keys move the ring, Enter/Space selects, H = hint,
  M = magnifier zoom lens, R = restart
- Streak multiplier (up to ×5), particle bursts, star ratings saved per
  level, hints cost 30 points, finishing fast earns a time bonus
- Fully accessible: live-region announcements, pause-on-tab-switch timer,
  sound toggle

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
