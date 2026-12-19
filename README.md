# Whisker Wings — Cat Courier of the Clouds

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/xingyunze988/whisker-wings-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/xingyunze988/whisker-wings-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A cozy arcade flight game in one self-contained HTML file. You are the cat
courier of the clouds, flying a little orange biplane with a parcel strapped
behind the cockpit, over rolling hills, a village strip and a lit runway.
Thread the golden target rings to build a combo multiplier, gather star-fish
along the way, and keep clear of grumpy storm clouds and birds — grazing
past one earns a near-miss bonus. Wind gusts arrive with a warning so you
can brace, shield and magnet pickups help on the rough stretches, and the
sky slowly melts from day into dusk as you fly. A lit instrument panel shows
altitude, airspeed and heading throughout.

## Play

Open `game/index.html` in any desktop browser. No network, no dependencies,
no build step. Or serve it:

```sh
npm start        # http://localhost:5191
```

## Controls

- **Steer**: ↑ / ↓ or W / S, or hold and drag with the mouse.
- **Throttle**: ← / → or A / D eases the airspeed down or up.
- **Golden rings**: fly through them to raise your combo multiplier.
- **Star-fish**: collect for points; a magnet pickup pulls them in.
- **Storm clouds and birds**: touching one costs a heart (you have 3);
  a shield pickup absorbs one hit.
- **Wind gusts**: a warning banner appears before each gust shoves the plane.
- **P** pauses, **M** mutes the synthesized sound effects. Your best score
  is kept in localStorage.

## Tech

Single HTML file (~27 KB), canvas rendering, WebAudio-synthesized sound,
zero network requests, works fully offline. `main.ts` (Node 22) builds the
make.fun dossier from `game/` and `screenshots/` with the kit's vendored
library in `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
