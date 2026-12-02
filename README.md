# Family Zoo — v10: Switchable Devices

A radio in the supply room, a feed dispenser in the petting zoo, a penny press in the gift shop — and the shop itself, whose description is stitched from a cycling phrase.

Step 10 of sixteen in the [Family Zoo](https://github.com/Johnesco/familyzoo) tutorial for [Chord](https://sharpee.net/chord/), the authoring language of the [Sharpee](https://sharpee.net) interactive fiction engine.

## What this step adds

- `switchable` and TURN ON / TURN OFF
- `on` clauses that fire when a device is used
- `define phrase pins, cycling` — a different line each time
- `{pins}` — binding a phrase into a description
- `singular of radios` — the radio's name is one of the few whose plural Chord cannot work out, so the story spells it

## The source

The whole step is one file: [`familyzoo-v10.story`](./familyzoo-v10.story) — the step before it plus the ideas above. Where it sits in the trail is on the [group page](https://johnesco.github.io/familyzoo/#familyzoo-v10).

## Playing and testing

```bash
npx sharpee play
npx sharpee test          # replays familyzoo-v10.tests/
python ../tools/build.py familyzoo-v10 --force
```

## Engine

Pinned in `package.json`, held across the whole `@sharpee/*` scope by an `overrides` block.

The 0.9.x TypeScript edition this replaced is kept in [`legacy/`](./legacy).
