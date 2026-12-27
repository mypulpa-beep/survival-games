# Driftwood Island

A small first-person 3D survival game that runs in the browser. You wash up on an island and have to stay alive for five nights, until a rescue ship arrives at sunrise. A full run takes about 12 minutes.

## Play

Open `index.html` in a browser. There is nothing to install or build, but the first load needs an internet connection because the 3D engine ([three.js](https://threejs.org)) and the fonts come from a CDN.

| | Keyboard and mouse | Phone or tablet |
|---|---|---|
| Walk, run | WASD, hold Shift to run | Drag with the left thumb, push far to run |
| Look | Mouse | Drag with the right thumb |
| Pick up, chop, mine, drink, fight | Click, or E | Act |
| Jump | Space | Jump |
| Crafting menu | Tab, then click an item, or use the arrow keys and Enter | Craft |
| Hold an item from the eight slots | 1 to 8, or the mouse wheel | Tap the slot |
| Build mode on, off | B | Build, Done |
| In build mode: pick a plan | 1 to 7, or the mouse wheel | Tap it |
| In build mode: build, turn, take down | Click, R, X | Build, Turn, Remove |
| Eat | F | Tap Eat |
| Pause, mute | Esc or P, M | Buttons at the top right |

## Rules

- Food and water run down all the time, and faster while you run. At zero you lose health.
- Start by picking up branches and small stones from the ground. They come back after a day.
- Trees need an axe and big rocks need a pickaxe. Each costs 3 wood and 3 stone. Trees give wood, rocks give stone, bushes give berries that grow back, palms also give coconuts, and the pond gives fresh water.
- Nights are cold and wolves come out, one more each night. A burning campfire keeps you warm and keeps wolves away.
- Other tools: a spear for wolves, a knife for twice the meat, a shovel to dig up potatoes and stones, a fishing rod for the pond or the sea, a torch for light and warmth, and a bucket that carries four drinks.
- The crafting menu holds tools and other items: torch, bucket, a shield that halves wolf bites, medicine and fruit salad. Campfires, shelters and house pieces are in build mode.
- Hold the shovel, fishing rod, torch or bucket to use it. The axe, pickaxe and spear come to hand by themselves.
- Eight kinds of things fit in the slots. The rest stay in your bag, and choosing a tool you own in the craft menu puts it in your hand.
- Cook raw meat and fish at a fire before you eat it.
- With a fire burning next to a shelter, you can sleep until sunrise.
- In build mode you hold a plan book and a hammer, and a see-through preview shows where the piece goes. Green means it fits, red means it does not.
- Floors, walls, doors, roofs and fences snap together into houses. Walls, fences and closed doors stop wolves, and a roof keeps the cold out. Look up to roof the square you stand in.
- Taking something down gives back about half of its materials.
- The game saves itself in your browser every few seconds.

## Changing it

Everything is in `index.html`. The numbers that set the difficulty (day length, nights to survive, recipes, food values) are together under the `tuning` heading in the script.
