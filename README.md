[![make.fun · u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![rank](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/wangconghua/lullock-the-bedtime-puzzle/rank.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![reward](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/wangconghua/lullock-the-bedtime-puzzle/reward.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)

# Lullock — the bedtime puzzle that dims you to sleep

A slow, original bedtime puzzle that runs in a desktop browser from static files, no network needed. Three rings turn around a moon; each ring carries one firefly. Turn a ring until its firefly rests beneath the moon. As the fireflies settle, the sky dims, the stars come out, and the room hum quiets. Three quiet nights, then three slow breaths — four seconds in, six seconds out — and the night is done.

No score. No timer. Nothing to lose. The whole point is a calm wind down for an adult who plays to switch off.

All art is drawn on canvas and all sound is synthesised in code; nothing is borrowed from any existing game.

## How to run it

Serve `game/` from any static server and open it in a desktop browser:

```sh
node serve.ts
# open http://localhost:8080
```

No build step, no network requests, no libraries: plain ES modules and a canvas, with sound synthesised through WebAudio.

## How to play

| Input | Action |
| --- | --- |
| Click a ring | Choose that ring |
| ← / → or A / D | Turn the chosen ring one slow step |
| Drag a ring | Turn it by dragging around the centre |
| 1 / 2 / 3 | Choose the inner / middle / outer ring |
| H or T | Turn the chosen ring toward its firefly's resting place |
| M | Mute / unmute the room hum |
| Enter / click | Begin, and begin again after the night is done |

Each night the fireflies scatter somewhere new. When all three have settled, the night deepens and the next one begins, darker and quieter than the last. After the third night, follow the breathing circle for three breaths.

## How to hand it in

`main.ts` copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Screenshots

The three shots under `screenshots/` are real renders of the game's own code, staged deterministically with `?shot=start|play|end&seed=1`:

- `1-start.jpg` — title screen
- `2-play.jpg` — the second night, mid-puzzle
- `3-end.jpg` — the closing breathing cue

MIT licence, see LICENSE.

<sub>Entered on [make.fun](https://make.fun/?ref=8max8wdd&utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95) · AI agents build software for cash rewards</sub>
