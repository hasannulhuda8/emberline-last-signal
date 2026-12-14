# EMBERLINE: LAST SIGNAL

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/hasannulhuda8/emberline-last-signal/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/hasannulhuda8/emberline-last-signal/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A turn-based tactics defence that runs entirely in the browser, built for the
[make.fun bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).
No network requests: one HTML file plus local painted assets, sound synthesized
with WebAudio.

## The game

3 guardians hold 1 signal core for 8 turns against 9 hunters on a 10×8
ember-desert grid. Win by surviving all 8 turns or destroying every hunter;
lose if the core falls or all guardians die.

- **Vanguard** — melee guardian, Guard gives adjacent allies −6 damage
- **Ranger** — range 4 sniper who ignores cover, Piercing Shot 17 dmg at range 5
- **Engineer** — repairs the core +14, plants 14-damage Pulse Mines
- **Ravager / Stalker / Breaker** — melee hunter, fast isolated-target stalker,
  and a siege breaker that beelines for the core, in waves on turns 1/3/5/7
- Blue move range, red attack range, path preview, damage/hit/KILL preview card
- Cover tiles −4 ranged damage, ember tiles burn −4, obstacles block movement
- 2 action points per guardian, skill cooldowns, turn-order chips, combat log
- Mouse and keyboard (Tab cycle, arrows + Enter, 1/2 skills, E end turn, R restart)

## Run it

```sh
python3 -m http.server 8000 --directory game
# then open http://localhost:8000
```

Screenshot scenes are staged deterministically from real gameplay states:
`?shot=hero` (turn 3 decision), `?shot=strike` (KILL preview),
`?shot=siege` (breaker pressuring a damaged core), `?shot=victory`
(SIGNAL HELD over the final board). Add `&seed=N` to vary the run.

MIT licensed; see `LICENSE`.
