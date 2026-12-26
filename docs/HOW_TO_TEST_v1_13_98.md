# How to test v1.13.98 — fast regen + infinite villager trades

Build: `DABREAKR_SMP_v1_13_98.mcaddon` — behaviour pack `1.9.82`, resource pack `1.0.20`.
Two things to test, ~5 minutes each, both doable alone with an operator account.

---

## 0. Before anything else (30 seconds)

1. Import the mcaddon, make sure **only one** copy of the behaviour pack is active.
2. Join, then run `/pet version` → must say **1.13.98**.
3. Open the content log (Settings → Creator → Content Log GUI) or your server console and look for this line:

   ```
   [Dabreakr FastRegen] active - Java-style regen running (naturalRegeneration was OFF at load, now OFF)
   ```

   * `active` = fixed, working.
   * `idle` = **not** working → tell me the exact line.

---

## 1. Fast regen — test in this order

The rule being tested: Java Edition regen. Fast rate ≈ **1 HP every 0.5 s** while you have **full hunger (10 bars) + saturation**;
slow rate ≈ **1 HP every 4 s** on 9+ bars with no saturation; **nothing** below 9 bars.

Set up: **Survival** mode, difficulty **Normal**, and `/effect @s clear` so no leftover effects.

| # | Do this | What you should see |
|---|---|---|
| R1 | `/gamerule naturalregeneration` | prints **false** — the addon owns regen (vanilla regen is off so the two never stack) |
| R2 | `/gamerule naturalregeneration true` then wait ~5 s, then check it again | it flips **back to false on its own** within ~5 seconds. This single step proves the module is loaded and running |
| R3 | Eat until the hunger bar is **completely full** (golden apple, steak, bread — anything) | hunger 10/10 |
| R4 | Take ~7 hearts of damage: `/damage @s 14` (or `/effect @s instant_damage 1 1`, or jump off a 4-block ledge) | you are on ~3 hearts |
| R5 | **Watch the health bar without eating again** and count | first ~6 HP come back fast — about **1 HP per 0.5 s (2 hearts per second)**; then it slows to **~1 HP per 4 s** once saturation is used up. Total to full from 3 hearts: roughly **15–25 s** |
| R6 | Do it again but with hunger at **8 bars or less** (`/effect @s hunger 20 8` drains it) | **nothing heals at all** — that is correct, not a bug |
| R7 | While healing, watch the hunger bar | it goes **down** as you heal (healing costs food, exactly like Java) |
| R8 | `/difficulty peaceful`, take damage | **1 HP per second**, no hunger cost at all |
| R9 | Creative or spectator, take damage | **no healing applied** |
| R10 | Die and respawn | healing restarts cleanly, no leftover hurry-up |

Fast way to *see* it instead of eyeballing: keep the hunger bar full by eating a golden apple **after** every 2 hearts of damage —
with saturation you get the fast rate; the difference from vanilla (1 HP / 4 s) is huge.

**What "broken" looked like before this build:** nothing at all healed, ever, and the log said `idle`.
If you still see no healing, send me: the `[Dabreakr FastRegen]` line, `/gamerule naturalregeneration`, and your difficulty.

Tunables if you want it faster/slower: `scripts/ext/fastregen/config.js` (inside the behaviour pack) —
`FAST_INTERVAL` 10 ticks, `FAST_SAT_CAP` 6, `SLOW_INTERVAL` 80, `PEACEFUL_INTERVAL` 20.

---

## 2. Infinite villager trades

Every offer in all 14 profession tables carries `max_uses: 999999999`, so **no offer should ever lock out**. What v1.13.98 fixed
is 49 offers that pointed at item names modern Bedrock deleted — those offers (and sometimes a whole profession table) failed to load.

### 2a. Fresh villagers only

⚠️ **Villagers that already existed keep their old trade list.** To test you need a villager whose profession is set *now*:

* Spawn a new one: `/summon minecraft:villager_v2 ~ ~ ~`, then place the workstation next to it (lectern → librarian,
  smoker → butcher, cartography table → cartographer, cauldron → leatherworker, stonecutter → stone mason).
* Or on an existing villager: **break its workstation and place it again** — it re-rolls trades from the fixed table.
* `/kill @e[type=villager_v2]` around your base first if you are unsure which ones are new.

### 2b. The lock test (this is the actual "infinite" check)

| # | Do this | What you should see |
|---|---|---|
| T1 | Right-click the new librarian | normal trade screen, offers show emeralds + paper, book + quill, etc. |
| T2 | **Trade the same single offer 25 times in a row** (sell paper for emeralds) | the offer **never** greys out / never shows the red ✗. In vanilla it locks after ~12 uses — that is the whole point of the change |
| T3 | Sleep once (or `/time set day` twice), come back, trade the same offer again | still open, count continues |
| T4 | Restart the server/world and trade again | still open |
| T5 | Trade enough to unlock the next tier | higher-tier offers appear normally (5 tiers for librarians) |

### 2c. Spot-check the offers that were actually broken

If one of these is **missing**, that profession's table did not load — tell me which one:

| Profession | Offer to look for | Was before |
|---|---|---|
| Cartographer | sells **empty map** for ~7 emeralds (and a banner) | `minecraft:map` → offer missing |
| Fisherman | buys **cod**, sells **cooked cod**, sells a **bucket of cod** | `fish` / `cooked_fish` / `bucket:2` → missing |
| Cleric | sells **lapis lazuli** | `dye:4` → missing |
| Farmer | sells **glistering melon slice** | `speckled_melon` → missing |
| Leatherworker | buys **turtle scute**, sells **leather horse armour** | `turtle_shell_piece` / `horsearmorleather` → missing |
| Butcher | buys **mutton** | `muttonraw` → missing |
| Wandering trader | `/summon minecraft:wandering_trader ~ ~ ~` → many offers, all repeatable | several legacy ids |
| Librarian | paper → emerald, and enchanted-book offers | `dye:0` (ink sac) → missing |

### 2d. Two known caveats (not regressions)

1. **Porkchop clash:** the pack's item restrictor deletes `porkchop` / `cooked_porkchop` from inventories, but the butcher still
   offers two porkchop trades — buy one and it disappears. Tell me if you want those two trades removed or porkchop allowed.
2. **Prices still drift** with demand (each offer has a `price_multiplier`), so a heavily farmed trade gets slowly more expensive.
   It still never locks.

---

## 3. What to send me back

Copy-paste is enough, I do not need video:

1. `/pet version` output.
2. The `[Dabreakr FastRegen] …` line from the content log.
3. R5 result: how long from 3 hearts to full, with a full hunger bar (rough seconds is fine).
4. T2 result: did any offer lock after 25 trades? (yes/no + which profession).
5. Anything from 2c that was missing.

If everything above passes, the fix is confirmed and I'll close both items.

---

## 4. How I already tested it (so you know what is proven vs. what needs your eyes)

* **Server-side, on a live BDS 1.26.71.1:** spawned a test player, ran the regen trace — 6 HP → 12 HP in 15 s with full hunger,
  food 20 → 17 and saturation 6 → 0, plus log lines `active …` and `first heal ok (+1.00 HP …) - writes accepted`.
  Also spawned villagers and triggered `minecraft:become_librarian` successfully with no content-log errors.
* **Trade tables:** all 279 offers validated against the real Bedrock 1.26.70 item registry
  (`node tools/validate_trades.js` → *no problems*), and the librarian table diffed against Mojang's shipped
  `librarian_trades.json` — identical structure (5 tiers, same offer counts, same keys), only `max_uses` differs.
* **What I cannot do from a headless client:** open the trade UI and click "trade" 25 times. That is exactly what T1–T5 are for.
