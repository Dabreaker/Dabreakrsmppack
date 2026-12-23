# DABREAKR SMP — Server Setup Guide (Java + Bedrock cross-play)

Full walkthrough to run the DABREAKR SMP Paper plugin with **Java and Bedrock players on the same server**.

---

## 1. Server requirements

| What | Value |
|---|---|
| Server software | **Paper 26.2 or newer** (26.3 stable recommended) |
| Java | **Java 25** (required by Paper 26.x) |
| RAM | 2–4 GB minimum |
| Ports | **25565 TCP** (Java players) · **19132 UDP** (Bedrock players) |

Install Paper: download from [papermc.io/downloads](https://papermc.io/downloads/paper), put `paper.jar` in a folder, run once, accept `eula.txt` (`eula=true`).

## 2. Install the plugin

1. Download `paper-plugin/DABREAKR-SMP.jar` from this repo.
2. Put it in your server's `plugins/` folder.
3. Restart the server.
4. `plugins/DabreakrSMP/config.yml` appears — edit it (see §5).

## 3. Bedrock cross-play — Geyser + Floodgate

1. Download **Geyser-Spigot.jar** → [geysermc.org/download](https://geysermc.org/download) (choose *Spigot/Paper*).
2. Download **Floodgate-Spigot.jar** → [geysermc.org/download](https://geysermc.org/download) (same page, "Floodgate" tab).
3. Put both jars in `plugins/` and restart.
4. Geyser config (`plugins/Geyser-Spigot/config.yml`):
   ```yaml
   bedrock:
     port: 19132          # Bedrock clients connect here (UDP)
   remote:
     address: auto
     port: 25565
     auth-type: floodgate # important!
   ```
5. Bedrock players now join using your **server IP + port 19132**. Floodgate prefixes their names (`.Player`), and no Java account is needed for them.

> Your plugin is Floodgate-aware: chest GUI menus (shop, /dabreakr menu, effects, gear) render **natively on Bedrock** through Geyser — nothing extra to configure.

## 4. Making yourself admin

In the server console: `op YourName`. Admins can use `/moneytoken`, `/rank set`, `/salah set`, `/ptag`, `/imageadmin`, `/gearop`, `/lobby set`.

## 5. Configuring the fun stuff (`plugins/DabreakrSMP/config.yml`)

| Section | What to set |
|---|---|
| `economy.start-cents` | Starter money in cents (`25000` = $250.00) |
| `duel.arena` | Set `a.x/a.z` and `b.x/b.z` to two open spots for duels |
| `duel.best-of` | `1` single fight, `3` best of three |
| `duel.kit` | Duel kit presets 0–4: armour (leather/iron/diamond/netherite), food, weapons, potions, health (10–60 HP), enchantments |
| `salah.*` | Prayer times (Asia/Dhaka defaults from the pack); admins can also `/salah set fajr 05:10` in game |
| `effects.price-cents` | Effect shop price per effect |
| `lobby` | `/lobby set` in game (admin) marks the lobby spot; safe zone: no damage, no PvP |
| `starter.kit` | Items given to brand-new players (`iron_sword:1`, `cooked_beef:16`, …) |
| `shop_items.json` | Your full 224-item price list (already included) |

## 6. Player command reference

**Menu:** `/dabreakr` — chest GUI with everything.

| Area | Commands |
|---|---|
| Shop & money | `/shop`, `/balance`, `/pay <player> <amount>`, `/baltop`, `/redeem <code>` |
| Travel | `/sethome` `/home [name]` `/delhome` `/homes` `/tpa` `/tpaccept` `/tpdeny` `/back` `/rtp` `/lobby` |
| Land | `/claim` `/abandon` `/trust <player>` `/untrust <player>` `/claims` |
| Teams | `/team create <name> <tag>`, `/team invite/accept/decline/leave/kick/promote/demote/color/desc/info/list`, `!` = team chat |
| Duels | `/duel <player>` → accept/deny, `/duel spectate <player>` |
| Pets | `/pets menu|stay|follow|summon|dismiss|name <name>` |
| Perks | `/rank`, `/feed` `/heal` `/craft` `/enderchest` (rank), `/gear` (rank gear), `/effects`, `/nv`, `/image list|<name>|url <url>`, `/sb`, `/playtime` |
| Salah | `/salah list` `/salah next` |
| Admin | `/moneytoken create <amount> [count] [days]`, `/rank set|unset <player> <rank>`, `/ptag <player> <tag>`, `/imageadmin add <name> <url>`, `/gearop <player>`, `/salah set|reset|test` |

## 7. Ranks (in game, as admin)

```
/rank set <player> knight    → KNIGHT  (30 days, $750 bonus, 5 homes, 24 claims, 2 pets, /feed /craft /heal /gear)
/rank set <player> royal     → ROYAL   (30 days, $2000, 8 homes, 32 claims, 3 pets, +/enderchest, 2 custom images)
/rank set <player> overlord  → OVERLORD(30 days, $5000, 12 homes, 48 claims, 4 pets, 4 custom images)
```
Money tokens (sellable ranks): `/moneytoken create 25 10` → 10 × $25 one-use codes for `/redeem`.

## 8. Notes & differences from the Bedrock pack

- Rank gear is **bound** (named + lore, cannot be dropped or stored in containers) — same as the pack.
- The Bedrock pack's zone coordinates/claims were per-block; here claims are **whole chunks** (`/claim`), max scales with rank.
- The effect shop is money-based here (the Bedrock version used claim tokens); prices and cooldowns are in config.
- Pets: the trial offers (creeper 12h, fox 24h, allay 72h) are given once per new player, one pet out at a time (rank raises this).
- Discord bridge (v79) was removed in your v81 — not ported.
