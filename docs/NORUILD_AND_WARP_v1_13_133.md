# No building in the cage + working /warp — v1.13.133

## Titan fight: nothing placeable, nothing breakable
* The **64 cobblestone are gone from the kit**. The kit is now netherite armour, sword, mace, axe, spear,
  bow + arrow, shield, 64 wind charges, 12 god apples, 32 steak, 10 totems, fight potions. Nothing placeable.
* Every kit slot is validated against the game's own block registry (`BlockTypes`), so a block item can
  never be handed out even if the config is edited later.
* Anything placeable a fighter picks up is swept out by the strict-kit audit.
* Placing and breaking is refused while you are in a fight:
  * **break** — `beforeEvents.playerBreakBlock` cancelled, the block never comes out
  * **place** — the item-use interact is cancelled (`beforeEvents.playerInteractWithBlock`), and any
    placement that still slips through is undone on the next tick
  * both gated on `titan/config.js → ALLOW_BUILDING` (currently `false`)
* Boot proof line: `[TitanEvent] no-build gate armed: building OFF, place=after-undo, break=before-cancel, interact=before-cancel`

## /warp
| Case | Before | Now |
|---|---|---|
| `/warp lobby` with a `lobby` saved by `/setwarp` | ignored it, went to the Titan lobby, could answer "not set up yet" | goes to the **saved** warp |
| `/warp lobby` with no saved warp | Titan lobby | Titan lobby (unchanged fallback) |
| `/warp <player-made warp name>` | opened the Public Warps menu | warps to it |
| `/warp <nothing matching>` | menu opened silently | "There is no warp called X" + pointer to `/warps` |

## Rig proof
* Joined a real fight through the FIGHT form (cage 1): kit had **0 placeable items** and **0 cobblestone**,
  `buildBlocked(fighter) = true`, a smuggled 5× cobblestone stack was swept to **0** within a second,
  and after leaving, `buildBlocked = false` with the player's own inventory restored.
* `/warp lobby` with a saved warp → landed at the saved spot `111,136,-28`; saved warp deleted → same
  command fell back to the Titan lobby `103,136,-23`; unknown name → plain refusal; no guard blocks `/warp`.
* 78 commands registered, 0 failed.
