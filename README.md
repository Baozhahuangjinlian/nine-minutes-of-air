# nine-minutes-of-air

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/Baozhahuangjinlian/nine-minutes-of-air/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/Baozhahuangjinlian/nine-minutes-of-air/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**NINE MINUTES OF AIR** — you wake in a sealed cistern maintenance room. Water is rising, you have nine minutes of air, and one steel door has three locks: a brass padlock, a keypad, and a symbol dial-wheel. **The room remembers every lock you open** — the flood drains to reveal painted digits, a supply shelf slides aside to expose a hidden niche, the light changes — and **Mara, on the intercom behind the door, remembers your choices** (whether you told her the truth, the order you opened the locks) all the way to the ending.

Every clue is deducible from the room itself: a depth-chart poster hides the answer in plain sight, a guard fish named Biscuit protects a sunken brass key, and the keypad code is painted under the flood, ordered by the pressure gauge's coloured ticks. Guessing is punished — wrong codes surge the water. A deduction journal draws the whole clue → item → lock → transformation chain as you prove each link.

## How to play

Mouse only. Hover any part of the room to see its verb (LOOK / TAKE / USE / TALK), click to act. Click an inventory item to select it, then click where to use it; some items combine (try a magnet and a ball of string). Press **J** for the deduction journal — time pauses while you think. The hint button only unlocks after 90 seconds stuck on the current lock.

## What's inside (true counts)

- **1 room, 3 locks** (brass padlock · 4-digit keypad · symbol dial-wheel), **18 hotspots**, **9 puzzles**, **8 items**, **4 endings** (dry escape, soaked escape, Mara opens the door, fix-the-pump secret)
- A room that **transforms** as each lock opens: draining flood reveals painted digits, shelf slides to a hidden niche, light shifts
- **Mara remembers**: truth/lies and lock order feed a trust score that can unlock an ending
- **Anti-bruteforce**: wrong keypad codes surge the water (−20s air), 3 wrong = 10s lockout; wrong dial order costs 15s
- **Deduction journal**: 11-link chain diagram with check-offs, clues noted, and a "Mara remembers" page
- 9:00 air countdown with rising water, valve wheel for borrowed time, generated WebAudio (no assets), one self-contained HTML file, no network

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser. Screenshot frames: `?shot=cover`, `?shot=keypad`, `?shot=journal`, `?shot=transformed`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9pgnb7y6&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
