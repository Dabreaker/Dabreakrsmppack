# Titan event — setup with the new menu (v1.13.101)

Build: `DABREAKR_SMP_v1_13_101.mcaddon` — pack `1.13.101`, BP `1.9.85`, RP `1.0.22`.
For the fight mechanics themselves (phases, attacks, rewards, cages) see `HOW_TO_TEST_TITAN_v1_13_98.md` — nothing in the fight changed, only the setup flow, the statue size and the cage-exit rule.

---

## 1. Install & verify

1. Import the mcaddon, activate **both** packs (one copy of the BP).
2. Join as **operator**, `/pet version` → `1.13.101`.
3. Content log should show `[DABREAKR] v1.13.101 modules: … titan-event` and `[Guard] anti-cheat armed …`.

---

## 2. Set the event up with the menu

Stand exactly where the thing should be, then run:

```
/daeventset
```

**TITAN EVENT SETUP** opens. One tap per point — it is saved at your feet and the menu comes straight back, so the whole event can be laid out in one sitting.

| Button | What it sets |
|---|---|
| **Spawn Allay** | entrance allay at the world spawn — click = mob fight lobby |
| **Spawn Titan** | entrance titan at the world spawn — click = mob fight lobby |
| **Mob Fight statue** | the Mob Fight click point in the lobby |
| **Titan Fight statue** | the statue that joins a fight |
| **Lobby Allay** | the statue that sends you back to the game |
| **Lobby landing spot** | where players arrive in the mob fight lobby |
| **Return point** | where "back to the game" drops people |
| **Cage spawns** | submenu — pick cage 1–20, then `player spawn` / `titan spawn`; it reopens so you can chain all 20 |
| **Respawn statues now** | re-places every statue at its saved point |
| **Show current setup** | prints the full `/dabevent status` list |

- **● green** = that point is already saved, **● red** = still empty.
- Text shortcuts still work if you prefer typing: `/daeventset titanfight`, `/daeventset lobby`, `/daeventcage 1 player`, …
- Everything here is operator-only (the command guard refuses it for normal players).

A cage only becomes usable once **both** its player spawn and its titan spawn are set — the cage submenu tells you which one is still missing.

---

## 3. What the statues look like now

- **Every statue is exactly 1 block tall** — including the two entrance statues (they used to be 2.5 blocks).
- **Allay statues are the white vanilla allay**, scaled to 1 block; Titan statues stay Bengal-titan shaped.
- **All of them are animated**: the Titan statues breathe, sway the tail and turn their head, the allay bobs and flaps its wings, and the server also floats each statue 0.16 blocks and slowly spins it so the motion is visible on any client.
- Each statue carries its own hovering name, so the 1-block ones still say what they do.
- The **Titan boss** is unchanged — still 2.5 blocks tall.

---

## 4. Cage rule change

Walking out of a cage **no longer ends anything**:

- you keep your place in the fight and your damage credit,
- you are not teleported back,
- the match does not end, even if everyone steps outside,
- the fight only ends when the Titan dies or an operator runs `/dabevent titan off`.

The cage radius (default 26) is a provisional number in `scripts/titan/config.js` (`CAGE_RADIUS`) — swap it once you have decided the real cage size. You get one chat line the first time you step outside, then silence.

---

## 5. Five-minute check

1. `/daeventset` → menu opens, all dots red on a fresh world.
2. Set **Spawn Allay** → statue appears at your feet, 1 block tall, bobbing and slowly turning, name "Allay - right click: enter Mob Fight".
3. Set **Mob Fight** and **Titan Fight** a few blocks apart → two statues, both 1 block, both animated, different names.
4. Cage spawns → cage 1 player + titan → `Show current setup` → `cages ready: 1 (1)`.
5. `/dabevent titan on`, click the Titan Fight statue → you land in the cage with the kit.
6. Walk out of the cage → chat: *"You are outside the cage. The fight goes on…"*, Titan still alive, you are still in the fight.
7. Walk back in, kill the Titan → `$100,000` paid once; kill again with the same player → no second payout.
