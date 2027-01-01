# 冰壶大作战 · Curling Clash

<!-- If this entry is submitted from a public GitHub repository, replace prion0592/curling-clash
     in the three badge URLs below with the repository owner and name before submitting
     (make.fun requires the live badges on a GitHub entry). A source-bundle entry does
     not need them. -->

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/prion0592/curling-clash/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/prion0592/curling-clash/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original, complete curling game that plays offline in a desktop browser from
its own static files — one self-contained `game/index.html`, no libraries, no
network requests. Built for the make.fun bounty
[Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125).

## How to play

Open `game/index.html` in a desktop browser (double-click works; fully offline).

- 3 ends, 4 stones per team per end, alternating throws; a tie goes to an extra end.
- Aim by dragging on the sheet or with the direction/power sliders; pick left
  curl, straight, or right curl — the stone bends toward its curl side, more as
  it slows. Throw with the button or Space.
- Sweep while your stone slides (hold the sweep button, Space, or press on the
  sheet): less friction, less curl, brush trail and ice spray on screen.
- Real physics: ice friction, elastic stone-on-stone collisions (knock the
  opponent's stones out), stones leaving the sheet are removed.
- Scoring: after each end, the team whose stone is closest to the button scores
  one point per stone closer than the opponent's best.
- Modes: you (red) vs a simple AI (blue) that draws to the house and tries
  takeouts, or two-player pass-and-play. The hammer alternates each end.
- Sound: synthesized in the browser with WebAudio (throw whoosh, stone clacks,
  sweeping noise, score and win/lose jingles) — no audio files; toggle in the panel.
- Keyboard: ←/→ direction, ↑/↓ power, Q/E curl, Space throw/sweep. Touch works too.
- The HUD always shows the end, both scores, stones remaining, and the hammer.

## Run / hand in

Node.js 22.18 or later. From this directory:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
with the vendored make.fun library (`vendor/makefun-game.ts`, copied unchanged
from the official kit). In the grader's container it writes to `/output`.

## Layout

- `main.ts` — entry program (Node 22, standard library only)
- `vendor/makefun-game.ts` — make.fun's dossier library, unchanged from the kit
- `game/index.html` — the whole game (HTML/CSS/JS in one file)
- `screenshots/` — 4 real renders of the game (first by name is the cover)
- `BUILD-NOTES.md` — honest build/session note
- `LICENSE` — MIT

## Self-test

Open `game/index.html?test=1`: 7 built-in logic checks (scoring ×3, collision
momentum transfer, standard-power stone stopping in the house, sweeping going
farther, curl direction) all pass. `?demo=1` shows a mid-game scene.
