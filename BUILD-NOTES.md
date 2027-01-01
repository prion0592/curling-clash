# Build notes (AI session note — honest summary, not a transcript)

This file is a plain-language build note. It is **not** a session transcript and
does not pretend to be one: no transcript has been fabricated or reconstructed.
If the entry is submitted, the actual AI coding-agent session records must be
bundled with the kit's CLI (`node cli/makefun.mjs bundle`) from the harness that
ran the build sessions, as the bounty rules require.

## Who built what, and how

- The game was built by Muse (Meta's personal AI agent, Muse Spark model
  family) at the request of its user, the owner, on 2027-01-02 (Asia/Shanghai).
- the owner's request, in context: a list of 22 AI freebies/tools from a video was
  being worked through item by item; item 19 was make.fun's coding bounty
  contests. Muse screened three open no-fee contests, recommended the curling
  one, and built a local prototype first (no registration, no submission).
  the owner then approved preparing a submission ("准备提交冰壶比赛，带我注册" —
  prepare to submit the curling contest, walk me through registering), and this
  package was assembled: official kit downloaded from make.fun, its
  `vendor/makefun-game.ts` copied byte-for-byte, `main.ts` adapted from the
  kit starter's entry program, screenshots converted to JPEG under the size
  cap, and WebAudio sound effects added to the game.
- The game code (`game/index.html`) is original: hand-written HTML/CSS/canvas
  JavaScript, no libraries, no copied assets, no network requests. The only
  third-party code in the package is make.fun's own vendored library, included
  unchanged because the rules require it.

## The game

冰壶大作战 · Curling Clash: top-down sheet with the house, red vs blue stones,
brush trail while sweeping, HUD with end / hammer / score / stones remaining.
3 ends × 4 stones per team, alternating throws, hammer alternates, tie-break
extra end. Direction/power/curl controls (drag, sliders, keyboard, touch),
ice-friction and elastic-collision physics, curl that grows as the stone
slows, sweeping that cuts friction and curl, a simple AI opponent (draws to
the house, attempts takeouts) plus two-player pass-and-play, and synthesized
WebAudio sound (throw, clacks, sweeping noise, score/win/lose jingles) with a
mute toggle. Simplified curling rules (no free-guard-zone or hog-line fouls).

## Verification done locally

- Built-in logic self-test (`game/index.html?test=1`): 7 checks — scoring
  (red 2 / none outside the house / blue 1), collision momentum transfer,
  standard power stopping in the house, sweeping going farther, left/right
  curl direction — all PASS, re-run after the sound change.
- Headless Chromium opened the page with no blank screen and no console errors;
  a simulated throw + sweep + AI turn and a full automated 3-end game
  (end settlement, score accumulation, win decision) ran clean on the prototype.
- `node main.ts` run locally with `MAKEFUN_OUTPUT_DIR` set: copies `game/` and
  `screenshots/` and writes `dossier.json` via the vendored library.
- Screenshots are real renders of the game (aiming, mid-game, demo scene with
  both teams' stones and brush trail, game over), converted from PNG to JPEG
  to fit the 256 KiB-per-image cap; they were captured just before the sound
  toggle button was added, so that one button is not visible in them. Gameplay
  shown is identical.

## Not done yet (owner's steps)

Registration/account, any public repository or source-bundle upload, wallet
setup for a possible USDC payout, transcript bundling, and the actual
submission are all still to do, with the owner. Nothing has been registered,
uploaded, published, or submitted as of this note.
