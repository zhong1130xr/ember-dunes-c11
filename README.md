# Ember Dunes — Caravan of the Three Oases

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/ember-dunes-c11/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhong1130xr/ember-dunes-c11/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Guide Zahra and her caravan across the desert. Twelve Sun Opals lie scattered between the dunes. Carry four to a sleeping water gate to restore the flow at Qamar Oasis, Zafira Wells or Palmshadow. You choose which gate to reach first.

![Zahra and the camels at the caravan camp](screenshots/01-caravan-camp.jpg)

## Play C11

Open [game/index.html](game/index.html) locally in a desktop browser with WebGL enabled. The game uses native WebGL, Canvas and Web Audio. All assets are in the HTML file, so you can play offline. To serve it locally from the repository root, run `python3 -m http.server 8080 --directory game` and visit [localhost](http://localhost:8080/).

Choose **Begin the crossing**. Follow the map to the opals and use **E** near a gate. Dash through a sand devil to avoid damage. Along the way, deliver Layla’s saffron parcel, escort Tam to Captain Rashid, or trade eight dates for water.

| Action | Controls |
| --- | --- |
| Walk | W, A, S, D |
| Look around and zoom | Drag the mouse or use the arrow keys, scroll to zoom |
| Dash | Hold Shift |
| Talk or activate a gate | E |
| Open or close the atlas | M |
| Mute audio | N |
| Restart | R |

## Along the route

| Sand devils | Qamar Oasis | Caravan atlas |
| --- | --- | --- |
| ![Two sand devils on the route](screenshots/02-sandstorm.jpg) | ![The water gate at Qamar Oasis](screenshots/03-qamar-oasis.jpg) | ![The atlas with landmarks and the active objective](screenshots/04-caravan-atlas.jpg) |

To revisit the four views, choose **View scenes** on the title screen. Use the arrow buttons to move between scenes and press **P** to hide the controls. The screenshots come directly from the game in Chromium.

## Build the competition dossier

Run the following from the repository root with Node.js 22.18 or later.

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

In PowerShell, run `$env:MAKEFUN_OUTPUT_DIR = "out"` followed by `node main.ts`. Use an empty output directory. The entry point copies the game and four screenshots, then writes `out/dossier.json` with [the unmodified kit helper](vendor/makefun-game.ts).

Built for [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000). Released under the [MIT License](LICENSE).
