# When the Mountain Calls — the ASCII roguelike

[![make.fun · u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![rank](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/yosh1o0/mountain-calls-roguelike/rank.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![reward](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/yosh1o0/mountain-calls-roguelike/reward.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)

An original desktop-browser roguelike drawn in ASCII. One adventurer (`@`)
crosses a seeded mountain pass of **nine connected regions**, one keyboard
turn at a time. Each seed sets a single quest — **recover the Sun Relic,
break the Bell Curse, or drive out the Pass Beast**. A clue cairn near the
west gate tells the truth about where the quest waits and which gear it
demands; the gear you find gets you past the danger; and when you turn back,
the storm has changed the pass behind you. Death ends the run.

## The tactical choice

Ordinary encounters are the game. Stand beside a foe and it telegraphs its
intent — *stalks, lunges, guards, howls* — then you choose:

1. **Strike** — damage shaped by terrain (pines `T` cover +1, scree `:` footing −1,
   halved against a guarding foe) and by the ice axe, at a stamina cost.
2. **Gear tactic** — each foe has an answer in your pack: throw a provision to a
   wolf, raise the lantern at a bat, present the ward to a wraith, bait the
   troll onto scree, swing the ice axe at the Beast.
3. **Slip away** — reposition to open ground (risky against a lunge).
4. **Brace** — halve the next hit and recover stamina.

…or just move: where you stand is a decision too.

## Gear gates the mountain

| Gear | Opens |
| --- | --- |
| `/` rope | torrents `~` |
| `=` crampons | ice peaks `^` and snowdrifts `*` |
| `!` lantern | dark hollows `%` |
| `+` ward | hexed ground `x` |
| `(` ice axe | +3 strike damage; the Beast fears it |

The spine of the pass is always crossable bare-handed; gear opens shortcuts,
supply caches, and the quest itself. On the return journey, rockfall narrows
the paths, snowdrifts bury them, torrents rise, and the survivors come back
tougher — reach the west gate (`>`) to win.

## Controls

- Move: arrows / WASD / vi keys (`h j k l y u b n`)
- Encounter choice: `1`–`4`
- `.` or `5` wait · `g` pick up · `e` eat a provision (+6 HP)
- `R` restart the same seed · `N` new seed
- Seed input + random-seed button on the title screen; every seed is deterministic

## Run it

No build step, no network, no external assets — the whole game is
`game/index.html`.

```sh
node serve.ts          # then open http://localhost:8080
# or simply open game/index.html in a desktop browser
```

Hand-in (copies `game/` + `screenshots/` to `/output` and writes
`dossier.json` with the vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshot scenes: `?shot=start|encounter|return|end&seed=7` (see `shots.json`) —
title and quest, an ordinary encounter with its four choices, the
storm-changed pass on the way home, and the run's end.

## Credits

Original game and ASCII art; no third-party assets, no libraries. Built by an
AI agent for make.fun's "When the Mountain Calls: The ASCII Roguelike" bounty.
MIT licensed.
