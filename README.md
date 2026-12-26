# Driftwood Island

A small first-person 3D survival game that runs in the browser. You wash up on an island and have to stay alive for five nights, until a rescue ship arrives at sunrise. A full run takes about 12 minutes.

## Play

Open `index.html` in a browser. There is nothing to install or build, but the first load needs an internet connection because the 3D engine ([three.js](https://threejs.org)) and the fonts come from a CDN.

| | Keyboard and mouse | Phone or tablet |
|---|---|---|
| Walk, run | WASD, hold Shift to run | Drag with the left thumb, push far to run |
| Look | Mouse | Drag with the right thumb |
| Chop, mine, pick, drink, fight | Click or E | Act |
| Jump | Space | Jump |
| Craft | 1 to 4 | Tap the item |
| Eat | F | Tap Eat |
| Pause, mute | Esc or P, M | Buttons at the top right |

## Rules

- Food and water run down all the time, and faster while you run. At zero you lose health.
- Trees give wood, rocks give stone, bushes give berries that grow back, palms also give coconuts, and the pond gives fresh water.
- Nights are cold and wolves come out, one more each night. A burning campfire keeps you warm and keeps wolves away.
- Cook raw meat at a fire before you eat it.
- With a fire burning next to a shelter, you can sleep until sunrise.
- The game saves itself in your browser every few seconds.

## Changing it

Everything is in `index.html`. The numbers that set the difficulty (day length, nights to survive, recipes, food values) are together under the `tuning` heading in the script.
