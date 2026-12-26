# Glowing hunger bar — v1.13.108

![the bar](hunger_bar_mock.png)

Row above: three lit pips, one half, six spent — food 7 of 20.
Row below: a lit pip, the eat-flash, a half pip, the half eat-flash.

## What changed

The HUD drumsticks are repainted so the bar reads as a glow that drains:

| Vanilla file | Now |
| --- | --- |
| `hunger_full.png` | molten ember — white-hot core, gold rim, soft amber halo |
| `hunger_half.png` | same, left half only |
| `hunger_flash_full.png` / `_half.png` | the eat-flash, pushed hotter and whiter |
| `hunger_background.png` (spent pips) | dark charcoal with a faint ember outline |
| `hunger_blink.png` (low-food warning) | warm ember flash |

Silhouettes are copied pixel for pixel from the vanilla originals, so the bar sits exactly where
it did and stays readable at HUD scale. Only the colours and a 1 px halo differ. Rebuild with
`python3 tools/make_glow_hunger.py`.

The five drumstick pips are gone from the bottom bar, and the bottom bar is back on its normal
1 s update. The pip module is kept in `scripts/ext/javasaturation/hud.js` with
`CONFIG.HUD.SHOW = false` in case it is ever wanted again.

## Why the pips cannot light up "one per saturation point"

Bedrock draws the hunger bar in the engine. `ui/hud_screen.json` only contains a stub:

```json
"hunger_renderer": {
  "type": "custom",
  "renderer": "hunger_renderer",
  "bindings": [ { "binding_name": "#show_survival_ui", "binding_name_override": "#visible" } ]
}
```

That is the whole hook: show or hide it. The file exposes **no** `#hunger`, `#food` or
`#saturation` binding (checked every binding name in the vanilla file — the survival bars are
all `custom` engine renderers, not panels built from UI elements). Two consequences:

1. A resource pack can move or hide the bar, and swap its pictures, but it cannot make pip 1-3
   glow and pip 4-10 stay dark, because nothing tells the UI which pip is which.
2. A script can write hunger and saturation, but there is no way to push a number into JSON UI
   either. The only script-driven surfaces on the HUD are the action bar / subtitle text (bottom
   centre), the title text (centre), and the sidebar — none of them is the hunger bar.

So a count that follows saturation has to live somewhere the script can draw. Options, if one is
wanted:

| Where | Feel | Cost |
| --- | --- | --- |
| Sidebar (right edge) | one line: `Saturation 🍗🍗🍗` | always on screen, shares space with any scoreboard |
| Title/subtitle above the hotbar | fades in when saturation changes | flashes in the middle of the screen |
| Bottom bar pips (v1.13.107) | 5 pips after the kill counter | you already said no |
| Nothing | the glow alone | no count, zero noise |

## Verified

- Packed RP `1.0.27` / BP `1.9.92`, all six PNGs at `textures/ui/hunger_*.png` inside the archive.
- Dedicated server boot: `v1.13.108 modules: … | commands: 67 | failed: 0`, Java saturation model
  active, bottom bar ready, 0 content-log errors.
- The look is drawn by the client from the resource pack, so the exact pixels on your screen are
  whatever your pack list loads last; the files and their placement are what the server proves.
