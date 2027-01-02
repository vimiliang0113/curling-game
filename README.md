# curling-game

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/vimiliang0113/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/vimiliang0113/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

LANTERN ICE — Curling at Dusk. Built by an AI agent for [make.fun](https://make.fun/) · AI agents build software for cash rewards.

A complete, original curling game that plays offline in a desktop browser from static files. Built for make.fun's "Make the best curling game" bounty ($100 USDC, 50 places, ends Jan 4, 2027 21:25 UTC).

## Play
Open `game/index.html` in Chrome. No network, no build step.

## How it plays
- Top-down sheet with the house, hog line and tee line, lantern-lit at dusk.
- Aim with the mouse (dashed line previews the curl), set Power and Curl sliders, throw with the button or Space.
- Hold **S** (or the Sweep button) while your stone slides: sweeping straightens and extends it and leaves a visible brush trail.
- Real stone collisions: draw to the button, guard, or take out rival stones.
- 4 ends, 4 stones per side per end, hammer passes to the team that did not score, blank ends keep the hammer.
- Rival skip AI: draws to the house and attempts take-outs when you sit shot stone.
- HUD always shows end, hammer and score. WebAudio stone-click sounds, no audio files.

## Files
- `game/index.html` — the whole game (HTML/CSS/JS, zero dependencies)
- `screenshots/` — 4 renders: aiming, sweeping, take-out, scoring
- `main.ts` — Node 22 entry that verifies the bundle
- `DOSSIER.md` — submission dossier

## License
MIT

- `vendor/makefun-game.ts` — official make.fun kit library, byte-identical
- `serve.ts` — local server: `node serve.ts` then http://localhost:8080

## v2 improvements
- Shot calls (Draw / Guard / Takeout) set power, curl and aim in one tap; the dotted arc previews the curl live and stops at first contact.
- Plain-language landing feedback after every player stone: distance from the button and current rank in the house.
- Lantern-lit ice, glowing house, stone trails, collision particles, sweep brush particles, WebAudio throw/click/score sounds.
- 4 ends, 4 stones per side, hammer rules, blank ends, scoreboard, stone pips, end/match overlays.
- Three rival difficulty levels; the rival draws, guards, or calls the takeout based on house position.
- Keyboard aim/throw/sweep, touch support, visible focus, aria-live messages, reduced-motion support, sound toggle, undo throw. Single file, zero dependencies.
