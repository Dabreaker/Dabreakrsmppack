# PvP arena statues — v1.13.129

Three new statue kinds, added from the normal statue manager.

**v1.13.129 models:** `PVP ARENA` and `START FIGHT` share the new crossed sword & axe emblem
(`dabreakr:pvp_statue`, static - no animation). `BACK TO LOBBY` is the normal player statue.
Resource pack **1.0.31** is required; a world pinning 1.0.30 must be repointed or the emblem is invisible.

## Operator setup (5 minutes)

1. `/pvpa arena spawn1` — stand where fighter 1 spawns, run it.
   `/pvpa arena spawn2` — stand where fighter 2 spawns, run it.
   *(This is the existing duel arena config; the PvP statues reuse it.)*
2. Inside the arena: `/pvparena set arena` — where players land when they enter.
   `/pvparena set exit` — where "Back" sends them if they have no return point.
3. `/statues` → **Add statue** →
   * **PvP Arena** — place it at spawn (entrance)
   * **Start Fight** — place it inside the arena
   * **Back** — place it inside the arena
4. `/statues respawn` to make sure they are placed.

## What each statue does

| Statue | Where | Right click |
|---|---|---|
| **PvP Arena** | spawn | teleports you into the arena and remembers where you came from (`/return` works afterwards) |
| **Start Fight** | arena | opens the fight menu: every available player (arena players listed first), or "wait in the queue" |
| **Back** | arena | leaves the arena — back to where you came from, else the exit point |

## The fight itself

* A normal `/pvpa` duel: same arena spawns, same kit presets (`DEFAULT_CFG`), same round scoring, spectators and
  inventory backup. Nothing about the duel engine was duplicated or changed.
* **Queue:** if two players are waiting, they are matched automatically the moment the second one joins.
* **Peaceful mode:** players in `/modes` Peaceful get *"You are in Peaceful mode, so you cannot fight. Run /modes
  and pick NORMAL first."* instead of a silent failure.
* A player who logs out leaves the queue automatically.

## Commands

`/pvparena` status · `/pvparena queue` · `/pvparena test` · `/pvparena set arena|exit` (operators)

Saved points live in the world dynamic property `dab:pvp:cfg`; the queue in `dab:pvp:queue`.
