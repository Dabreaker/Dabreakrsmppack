# How to test the Titan mini-game (v1.13.98)

Build: `DABREAKR_SMP_v1_13_98.mcaddon` — BP `1.9.82`, RP `1.0.20`.
The Titan event itself is unchanged since v1.13.97; v1.13.98 only touched fast regen and villager trades, so you can test
everything with one install.

Everything below is done in game, as an **operator**. Full run ≈ 25 minutes; the **10-minute smoke test** is at the bottom.

---

## 0. Verify the install (1 minute)

1. Import the mcaddon, activate **both** packs (one copy of the BP only).
2. Join as operator, `/pet version` → **1.13.98**.
3. Console/content log should show:

   ```
   [DABREAKR] v1.13.98 modules: bottom-bar, ..., titan-event | commands: 67 | failed: 0
   ```

   `titan-event` in the list and `failed: 0` are the two things that matter.
4. `/dabevent status` → a wall of lines, every point `§cnot set` on a fresh world. That is the command working.

---

## 1. Build a minimal arena (5 minutes, creative is fine)

You only need **one cage** to test the whole loop.

| Thing | What to build |
|---|---|
| **Cage 1** | Enclosed box, roughly **15×15×8** inside, solid walls, no exit. Whole cage must stay within **26 blocks** of the player spawn (that is the lock radius) |
| **Cage 1 player spawn** | Centre of the cage, on the floor |
| **Cage 1 titan spawn** | **8–12 blocks** away from the player spawn, same floor |
| **Lobby** | Any 6×6 platform, somewhere safe, with room for 2 statues |
| **Return spot** | Where "back to the game" should drop players (your normal spawn) |

Optional second cage only if you want to test the "4th player goes to the next cage" rule (§6).

---

## 2. Save the points (2 minutes)

Stand **exactly** where each thing should be, then run the command. Look straight down when you set a statue point.

```
/dabeventcage 1 player          ← stand on cage 1's player spawn
/dabeventcage 1 titan           ← stand on cage 1's titan spawn
```

Then `/dabevent status`. Check:

- mode line reads **OFF (practice, no rewards)** — fresh installs start OFF, always test OFF first
- all 7 points show **green coordinates**, not `not set`
- `cages ready: 1 (1)` and `3 players each`
- content log: `[TitanEvent] N statue(s) placed.`

---

## 3. The statues (3 minutes)

| # | Do this | Expected |
|---|---|---|
| S1 | Look at the statues | Entrances: **2.5-block** Titan / Allay. Lobby: **1-block** Titan statues. **All animated** — Titans hover, sway side to side, turn their head and wag their tail; the Allay bobs and flaps | 
| S2 | Read the names above them | `Bengal Titan - enter Mob Fight`, `Titan Fight - right click: fight the Titan`, `Mob Fight - right click`, `Allay - back to the game` |
| S3 | Right-click the **entrance Titan** | Teleported to the **mob fight lobby** + a chat line about the event mode |
| S4 | Right-click the small **Mob Fight** statue | Chat: mob fights are not open yet, use the Titan Fight statue. Nothing else |
| S5 | **Punch** any statue (left click) | Same as right-clicking it — third fallback path |
| S6 | Right-click the **block** a statue stands on, **empty hand** | Also opens it (safety net) |
| S7 | Console after any of the above | `[TitanEvent] click titanfight by <yourname>` ← **if this line is missing, the click never reached the server, tell me** |
| S8 | `/kill @e[family=event_portal]`, stand within 64 blocks, wait ~10 s | Statues come back on their own |
| S9 | `/dabevent respawn` | `N statue(s) placed.` and they snap back instantly |

---

## 4. Practice fight — event **OFF** (6 minutes)

Click the **Titan Fight** statue.

| # | Do this | Expected |
|---|---|---|
| P1 | Look at your inventory | Diamond helmet/chest/legs/boots (Protection III), diamond sword (Sharpness IV), bow (Power III + Infinity), 1 arrow, 12 golden apples, 32 cooked beef, 64 cobblestone |
| P2 | Check the item you were carrying | Gone from the hotbar — it is **snapshotted, not deleted** |
| P3 | Look at the Titan | Spawns with a **hovering bar above its head**: `\|\|\|\|\|… 600/600`. **No** boss bar at the top of the screen |
| P4 | Wait ~2 s | It **roars** (head back, jaw open) then starts hunting you |
| P5 | Stand 8–10 blocks away | It **crouches, leaps** — blue rings mark the landing spot. Get caught: ~**16 dmg** (8 hearts) raw, ~7 with the kit |
| P6 | Stand next to it | **Swipe** (body twists) ~10 dmg, or **Roar** ~6 dmg + knockback + Slowness |
| P7 | Hit it for **40+ damage in one hit** | Short **flinch** recoil (max once every 1.5 s, never mid-attack) |
| P8 | Damage it to 396 HP (**66%**) | Roar + **phase 2**: faster, and the **crystal storm** starts (ring under your feet, ~1 s later it hits for 9) |
| P9 | Damage it to 198 HP (**33%**) | Roar + **rage**, 3 storm rounds |
| P10 | Walk out of the cage door | **Allowed** (event OFF) — the fight ends for you |
| P11 | Corner it against a wall | It steps **sideways** along the wall instead of grinding into it; if fully boxed in it teleports back to its spawn |
| P12 | Run around for a minute | It never leaves the cage (leash 20 blocks from its own spawn) |
| P13 | Die on purpose | You respawn **at the cage**, kit **re-given** in full, your real inventory stays safe |
| P14 | `/dabevent status` while inside | `cage 1: 1/3 players, titan 600/600` |

Boss numbers: **600 HP** (3× an Ender Dragon), **2.5 blocks** tall, phase 2 at 66%, phase 3 at 33%.

---

## 5. Real fight — event **ON** (6 minutes)

Run `/dabevent titan on`. You get a chat line about the lock + rewards.

| # | Do this | Expected |
|---|---|---|
| O1 | Click the Titan Fight statue | Into the cage as before |
| O2 | Try to walk/teleport out | **Blocked** — "you are still in a fight" style message; the cage lock radius is 26 blocks |
| O3 | Kill the Titan (solo = 100% of the damage) | Kill message with your share, then **$100,000** and **1 permanent Bengal Titan** in `/pet` |
| O4 | `/pet` → check the pet | Titan present, `/pet version` etc. still fine; you can only hold up to the normal pet limit for that kind |
| O5 | `/dabevent titan off` in the middle of a fight | All running fights end, everyone goes back to the mob fight lobby, no rewards |
| O6 | With **2–3 players**: let A do most of the damage, B a few hits, C only one tag (< 12%) | A and B get money + pet, **C gets a message that they needed more than 12%** — no money, no pet |
| O7 | Kill it while event is OFF | `You did N% of the damage. Event is OFF: no rewards` — no money, no pet |

---

## 6. Groups and queueing (2 minutes, needs 2–3 accounts or a friend)

| # | Do this | Expected |
|---|---|---|
| G1 | Set up cage 2 (`/dabeventcage 2 player|titan`) so it shows as ready | `cages ready: 2 (1, 2)` |
| G2 | Send 3 players through the statue | All 3 land in **cage 1** (`1/3`, `2/3`, `3/3`) |
| G3 | Send a 4th | Routed to **cage 2**, not a "full" error |
| G4 | Everyone leaves/kills | Cage frees up, next player lands in cage 1 again |

---

## 7. Persistence (2 minutes — the thing people forget)

| # | Do this | Expected |
|---|---|---|
| H1 | Restart the world/server | Statues come back at their saved points, mode stays as you left it |
| H2 | `/daevent`… `/dabevent status` after restart | Same points, same mode |
| H3 | Move the Titan Fight statue: stand elsewhere, `/daeventset titanfight` | Old statue removed, new one appears at your feet — the **Mob Fight** statue does not move (separate point) |
| H4 | `/dabevent reset` (if you want a clean slate) | Points cleared, statues gone, mode OFF |

---

## 8. What to send me back

1. `/pet version` + the `[DABREAKR] v1.13.98 modules: … failed: 0` line.
2. `/dabevent status` output (screenshot or paste).
3. Anything that failed, with the console line next to it — especially:
   * `[TitanEvent] click …` present or missing when a click does nothing
   * `[TitanEvent] …` errors
4. Which animation actually played: idle breathing / walk / roar / swipe / leap / storm / flinch — and whether the statues
   visibly move.

---

## 10-minute smoke test (minimum viable check)

1. Import v1.13.98 → `/pet version` = 1.13.98, log shows `titan-event … failed: 0`.
2. Build one 15×15 cage + a lobby platform. Save: `lobby`, `titanfight`, `mobfight`, `lobbyallay`, `return`, `dabeventcage 1 player`, `dabeventcage 1 titan`.
3. `/dabevent status` → all points green, `cages ready: 1 (1)`.
4. Statues visibly **moving**, correct **names**, lobby ones **1 block**, entrances **2.5 blocks**.
5. Right-click the entrance Titan → you land in the lobby; console shows `[TitanEvent] click spawntitan by <you>`.
6. Click the Titan Fight statue → in the cage, kit on, hovering `600/600` bar, no boss bar.
7. Let it hit you once (leap or swipe) and hit it back hard once (flinch).
8. `/dabevent titan on`, kill it, confirm **$100,000 + titan pet**.
9. `/dabevent titan off`.

If those nine pass, the mini-game is good.
