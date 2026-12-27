# Statues — v1.13.111

One system now owns every clickable statue on the server, and there are four kinds:

| Kind | Entity | Tag | Right click does |
|---|---|---|---|
| **Survival** (player statue) | `dabreakr:player_statue` | `survival` | teleports the player to the world spawn — this is how a newcomer starts playing |
| **Server features** (white allay) | `dabreakr:feature_statue` | `server features` | opens the full `/dabreakr` menu |
| **Mob fight** (allay) | `dabreakr:allay_portal` | `allay` | sends the player to the mob-fight lobby |
| **Titan fight** | `dabreakr:titan_portal` | `titan` | puts the player in the Titan fight |

All four are 1 block tall, show a hover name, can be clicked while holding an item, and **never rotate** —
a facing is stored with the statue and applied once when it is placed.

---

## Where the menu is

* `/statues` (operators) → the **Statue Manager**.
* `/daeventset` → **Statue manager** button (same menu, next to the Titan point menu).

The manager shows `statue count · whether the spawn lobby is set · whether the world spawn is
overridden`, then one button per statue and the extra tools underneath.

### Adding

`+ Add a statue here` → pick a kind → the statue is placed at your feet and turns to face you.
Nothing else to type; the id (`#3`, `#4`, …) is what the list shows.

### Editing one statue

Open it from the list:

| Button | Effect |
|---|---|
| Teleport to it | stand next to the statue |
| Set facing | 8 headings (N, NE, E, SE, S, SW, W, NW) or **Face me** |
| Rename | free text, `§` colour codes allowed — this is the hover name |
| Move to my feet | takes your current position **and** heading |
| Change what it does | swap the kind (survival ↔ features ↔ allay ↔ titan) |
| Enable / Disable | disabled statues are deleted from the world but kept in the list |
| Remove this statue | deletes the record and the entity |

### The two saved points

| Menu | What it is |
|---|---|
| **Spawn lobby point** | where a first-time player with **under 60 s** playtime is teleported on join. Newcomers land here and the statues are the menu: the SURVIVAL statue sends them to the world spawn. |
| **World spawn** | what the SURVIVAL statue sends players to. By default the real world spawn; you can override it here and go back to the real one at any time. |

`Put every statue back` re-checks the whole world: re-places statues whose chunk reloaded, deletes
duplicates and strays left behind by removed records, and reports `N checked, M placed, K stray(s) removed`.

---

## Commands (all operator-only)

```
/statues            open the manager menu
/statues respawn    put every statue back
/statues list       print the setup in chat (also what the console sees)
/statues lobby      save the spawn lobby at your feet
/statues spawn      save the world-spawn override at your feet
/statues test       teleport yourself to the lobby, exactly like a newcomer
```

## Newcomer flow

1. Player joins for the first time → `playerSpawn` with `initialSpawn` → playtime from the HUD tracker is
   checked (`hud/data.js`).
2. Under **60 s** and a spawn lobby is set → teleported there 40 ticks after spawn (so the client has finished
   loading) with a short chat explainer.
3. They walk up to a statue: **SURVIVAL** → world spawn, **SERVER FEATURES** → `/dabreakr`, the others →
   their fights.
4. If the login-lobby module (`lobby/main.js`) is enabled it owns the join flow — the statue newcomer hop
   stands down so the two never teleport a player at the same time.
5. Constant `NEWCOMER_SECONDS: 60` in `scripts/statues/config.js`; set the lobby point with `/statues lobby`.

---

## Self-healing

Every 5 seconds (`TICK_HEAL: 100`) each saved statue is checked: missing → placed, pushed away or
duplicated → removed, wrong name → renamed. Damage snaps it back to its saved position and heading
(`MATCH_DISTANCE: 1.5`). The registry, the lobby point and the spawn override are world dynamic
properties (`dab:statues`, `dab:statues:lobby`, `dab:statues:spawn`), so a restart or an unloaded
chunk loses nothing.

## Verified on a server (v1.13.111)

```
[T] statues:
  added        -> 2 spawned, types [dabreakr:feature_statue, dabreakr:player_statue],
                  tags  [dbk_statue+survival, dbk_statue+server features],
                  names SURVIVAL / SERVER FEATURES, yaws 90 / 180
  reaim        -> 1 entity, yaw 0          (replaced, not spun)
  rename       -> new hover name applied
  click survival -> player moved from 109,136,-22 to the world spawn 104,32767,-27  (movedToSpawn: true)
  newcomer     -> sendToLobby teleported the player to the lobby point
  sync         -> { placed: 0, swept: 1, total: 2 }   (a planted stray was removed)
  removed      -> 0 entities, 0 records
```

Boot line: `[DABREAKR] v1.13.111 modules: … titan-event, statues | commands: 69 | failed: 0`.

**Still needs a human hand:** actually right-clicking a statue in a client (the interaction event can only be
tested with a real controller/touch input) — the code path is the same one the Titan statues have used since
v1.13.101, and a block-click safety net exists for missing the thin models.
