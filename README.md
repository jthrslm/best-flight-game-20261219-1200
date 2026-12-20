# best-flight-game-20261219-1200

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/jthrslm/best-flight-game-20261219-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/jthrslm/best-flight-game-20261219-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

**Skyline Rings — Dawn Patrol**: a pseudo-3D ring-threading flight game in one
offline HTML file. Pilot a red biplane-style runabout over patchwork fields,
coast and canyon, threading golden rings against the clock.

## How to play

- Steer with arrow keys / WASD, or move the mouse (touch drag works too).
- Hold Shift or Space to boost; P pauses.
- Each ring threaded scores points, builds your combo and adds +3 seconds.
  Dead-centre passes earn a bonus.
- Mind the birds — three strikes end the flight. Crosswinds push you sideways
  on the later courses.
- Clear at least 60% of a course's rings to advance: Dawn Patrol, Midday
  Coast, then Dusk Canyon. Unused time converts to bonus points.
- HUD shows ring pips, score/combo, timer, hull, wind, altitude and speed,
  plus a guide arrow toward the next ring. Best score is kept locally.

Sound is synthesized with WebAudio (ring chimes, bird-strike thud); no assets,
no network requests. Open `game/index.html` in a browser, or serve locally
with `node serve.ts` and visit http://localhost:8080.

MIT licensed.
