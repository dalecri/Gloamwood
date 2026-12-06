# Gloamwood

A floating forest island you watch over, drawn entirely in ASCII from an isometric angle. The creatures live on their own. You play the sky: change the weather, the time and the seasons, add or remove creatures, and watch the island react.

Gloamwood is the night-time sibling of [Little Vale](https://heycristobal.com/ASCII-VISUAL-PROJECTS/little-vale.html).

![Gloamwood at night](screenshot.jpg)

## Play

Open `index.html` in any modern browser. It is one self-contained file with no build step, no accounts and no backend, and it works on iPad Safari. It needs the internet only for the Space Mono font, and falls back to a system monospace font without it. Progress saves in your browser.

## Controls

| Action | Touch | Mouse / keyboard |
| --- | --- | --- |
| Zoom | Pinch, or the `-` `+` buttons | Scroll wheel, or `-` `+` keys (`Z` toggles) |
| Rotate the island | Twist with two fingers, or the rotate buttons | `Q` / `R` |
| Pan (when zoomed in) | Drag | Drag |
| Follow a creature | Tap it | Click it |
| Place a creature or element | Pick it in the dock, then tap the island | Same, with clicks |
| Chronicle (what happened) | Book button | `J` |
| Sound | Speaker button | `M` |
| Pause | Time tab | `Space` |

## The dock

- **Weather:** clear, rain, storm, snow, fog, wind.
- **Time:** dawn, day, dusk, night, pause, 1x or 4x speed, and the four seasons. Seasons only change when you pick one, unless you turn on **Cycle**.
- **Beings:** deer, fox, rabbit, owl, frog, kodama, wisp, and **Remove** (tap a creature to send it away). You can also send a creature away from its card while following it.
- **Elements:** tree, fern, flowers, glowing mushroom, lantern, rock, water, lightning, and clear.

## Who lives here

- **Cali, Neo, Ramses and Diego**, four cats with their own personalities. They are permanent residents and can't be sent away.
- **The groundskeeper**, who rakes the Japanese garden and lights the stone lantern at night.
- Deer, rabbits, a fox, owls, frogs, kodama (tree spirits that appear when the wood is healthy), wisps (which light the lanterns at night) and fireflies.

## How the island reacts

- **Rain:** the cats shelter under the old tree, frogs come out, mushrooms sprout, the gravel gets scuffed and the groundskeeper rakes it smooth again.
- **Snow and winter:** snow settles, the ponds freeze over the koi, and the cats pile up together.
- **Storms:** lightning can set a pine on fire. Creatures nearby run, the tree burns to ash and later grows back as a sapling. In wind, sparks can spread.
- **Dusk and night:** the fox gently chases rabbits (they always get away), owls wake up and wisps light the lanterns.
- **Balance:** too many deer eat the ferns down, and some wander off. The **harmony** number at the top tracks the health of the wood.

## Tweaking

The main settings sit in `KNOBS` near the top of the script in `index.html`:

| Knob | What it does |
| --- | --- |
| `DAY_SECONDS` | Real seconds for one full day at 1x |
| `SEASON_DAYS` | Days per season when Cycle is on |
| `MAX_BEINGS` | Population cap, keeps iPads smooth |
| `FOG`, `GLOW` | Base fog and glow strength |
| `FIREFLIES` | Fireflies on a summer night |
| `TREE_DENSITY`, `SEED` | Starting forest layout |

Colours live in the `C` object just below `KNOBS`.

## Credits

Made by [Cris D'Alessio](https://heycristobal.com). The display font is Alpha Lyrae, carried over from Little Vale.
