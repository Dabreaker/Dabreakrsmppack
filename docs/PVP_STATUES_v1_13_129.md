# PvP statues — v1.13.130

| Statue | Kind | Model | Right click |
|---|---|---|---|
| PVP ARENA (at spawn) | `pvp` | crossed diamond sword & axe, `dabreakr:pvp_statue` | enter the PvP arena |
| START FIGHT (in arena) | `pvpfight` | same emblem | opens **/pvpa** itself (menus.js openMainMenu) |
| BACK TO LOBBY (in arena) | `pvpback` | player statue, `dabreakr:player_statue` | leave the arena |

## The emblem model
Built from Mojang's own `textures/items/diamond_sword.png` and `diamond_axe.png`:

* sprite pixels merged into rectangles — 71 for the sword, 49 for the axe — then extruded 1 pixel deep
* 123 boxes in 3 bones (`base`, `sword`, `axe`), 256x256 generated atlas
* fronts are the untouched sprite pixels, sides take a darkened edge tone
* sword leans 46 deg left, axe 40 deg right; crossing at 52% along the sword and 44% along the axe
* **static**: no animations, no idle bob
* 1.17 blocks tall, 1.12 wide, sits flush on a two-step stone plinth with a red accent

Regenerate it with `python3 tools/mkstatue3d.py`, preview with `python3 tools/pvp_set_preview.py`.

## Setup (unchanged)
1. `/pvpa arena spawn1` and `/pvpa arena spawn2`
2. `/pvparena set arena` and `/pvparena set exit`
3. `/statues` -> Add -> PvP Arena (at spawn), Start Fight + Back (inside the arena)
4. `/statues respawn`
