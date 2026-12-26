# DABREAKR SMP v1.13.99 — Anti-cheat + Titan fixes

Everything below is enforced **on the server**, inside the behavior pack, on every single command call.
Nothing is "hidden in a menu" — a player who types the command or calls it from a mixin gets refused.

---

## 1. Command guard (all 67 commands)

The pack registers 67 commands. Every one of them now passes a guard **before** its callback runs
(`core/diag.js` wraps the registration; `security/guard.js` holds the policy). Three layers:

### Layer A — operators / owners only (24 commands)

`/shopadmin /ranktoken /rankadmin /moneytoken /derank /gearop /gearnorank /zone /zonecreate /zoneremove /zonelist
/naturalfloor /floorneu /crules /crulelist /track /ptag /pvp /lobby /temptp /disband /dabevent /daeventset /dabeventcage`
plus `/pvpa arena …` and `/pvpa aud …` (a normal player can still use `/pvpa` for duels).

Blocked with: `§cYou do not have permission to use this command.`

### Layer B — no advantage, no way out (27 commands)

Refused while you are **in a Titan fight**, **in a PvP duel**, or **in the login lobby**:

| group | commands |
|---|---|
| heal / food / effects | `/feed` `/heal` `/potion` `/es` |
| gear, items, storage | `/gear` `/craft` `/enderchest` `/ah` `/shop` `/sellgui` `/repair` `/giveitems` `/pet` |
| teleports | `/home` `/thome` `/sethome` `/delhome` `/homes` `/tpa` `/tpaccept` `/tpdeny` `/tpcancel` `/back` `/return` `/warp` `/gateways` |
| all-in-one menu | `/dabreakr` (its buttons dispatch commands, so it is closed while you are locked in) |

Still allowed mid-fight on purpose: `/pay`, `/balance`, `/baltop`, `/sidebar`, `/team`, `/rank`, `/redeem`, `/pvpa`.

### Layer C — teleport lock

The Titan cages now register a blocker with the PvP rules module (`core/rules.js` → `addTeleportBlocker`),
which is the *same* function `/home`, `/tpa`, `/back`, `/return`, gateways and RTP consult before moving you.
So even a future teleport command can't pull a fighter out of a cage.

### Logging

Every block is written to the server log — cheat attempts are visible, not silent:

```
[Guard] anti-cheat armed: 24 staff-only, 27 no-advantage commands, titan teleport lock on
[Guard] TestGina blocked /shopadmin (staff only)
[Guard] TestGina blocked /home (titan fight)
```

---

## 2. Titan fight: the kit disappears on death

- On death, the fighter's body is emptied **first**, then any other dropped kit stack is deleted
  (three sweeps at 1, 8 and 25 ticks, 6-block radius, kit items only).
- The player is then returned to the cage and given a fresh kit, exactly as before.
- Result in test: `death: 10 dropped kit stack(s) removed` → `0` item entities left on the ground.

## 3. Titan fight: kit-only inventory

- Anything that is **not part of the kit** is deleted on sight (checked every 10 ticks): a smuggled
  netherite sword, a stack of diamond blocks, an ender-chest stash, potions — gone, with a chat warning.
- Potion effects are stripped when you enter a cage (no bought buffs carried in).
- Creative / spectator inside a cage = **ejected with no reward**.
- Kit itself is untouched: `diamond_sword, bow, arrow, golden_apple x12, cooked_beef x32, cobblestone x64`
  + full diamond armour stays intact.

## 4. One Titan reward per player

- Reward claims are written to a world dynamic property (`dab:evt:paid`), so it survives death,
  respawn, leaving the cage and a full server restart.
- Second kill: no money, no second pet, chat says *"You already claimed the Titan reward once."*
- `/dabevent status` shows how many players already claimed.
- `/dabevent reset` wipes the setup **and** the reward history (fresh event / new season).

Test result: first kill `$100,000` paid, second kill `$0`, paid-claim count `1`.

---

## Config switches (`scripts/titan/config.js`)

```js
CLEAR_EFFECTS_ON_JOIN: true
STRICT_KIT_ONLY: true
KIT_VANISH_ON_DEATH: true
ONE_REWARD_PER_PLAYER: true
SURVIVAL_ONLY: true
```

---

## 5-minute in-game check

1. Join as a normal player (no operator tag) → `/shopadmin`, `/dabevent status`, `/pvpa arena` → all refused.
2. `/home`, `/ah`, `/feed` still work when you are not fighting.
3. Click the Titan Fight statue, wait to be put in a cage, then try `/home`, `/back`, `/ah`, `/feed` → refused;
   `/pay` and `/balance` still work.
4. Drop a netherite sword into your hotbar → it disappears within a second, kit stays.
5. Let the Titan kill you → nothing drops on the floor, you respawn in the cage with a fresh kit.
6. Kill the Titan with `/dabevent titan on` as an operator → `$100,000` + Titan pet.
7. Kill it a second time with the same player → no money, message says the reward was already claimed.
   `/dabevent status` shows `players who already claimed the reward: 1`.

---

**Version:** pack `1.13.99`, BP `1.9.83`, RP `1.0.21` — `DABREAKR_SMP_v1_13_99.mcaddon`
(1,381,245 bytes, 339 files, md5 `189647534dc4143bfc4dba7662f67672`), commit `94252d5`.
