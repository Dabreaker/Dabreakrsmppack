# DABREAKR SMP — Paper Plugin (Java + Bedrock cross-play)

This is the **Paper server plugin** version of the DABREAKR SMP add-on. Same features, same prices, same rules — but running on a Paper server so **Java and Bedrock players play together**.

- **File:** `DABREAKR-SMP.jar` (this folder)
- **Server:** Paper 26.2+ (drop the jar into `plugins/`, restart)
- **Bedrock players:** join through **Geyser + Floodgate** (install both plugins on the same server; Bedrock clients connect to UDP port 19132). Every feature works the same for them — chest GUI menus (shop, menus) open natively.

## Modules (v1.0.0)
| Module | What it does |
|---|---|
| Pets | Fox / Cloud Creeper / Cherub Allay — follow, stay, rename, trial offers, allay fetch, creeper explosion guard |
| Teleports | `/sethome` `/home` `/delhome` `/homes` `/tpa` `/tpaccept` `/tpdeny` `/back` `/rtp` — combat tag blocks escaping |
| Economy | Cents-based money, starter balance, `/balance` `/pay` `/baltop` |
| Shop | Chest GUI with your full 224-item price list, buy = left-click, sell = right-click |
| Claims | `/claim` `/abandon` `/trust` `/untrust` `/claims` — chunk protection incl. containers, doors, pistons, explosions |
| Ranks | KNIGHT / ROYAL / OVERLORD (30 days): bonus money, home/claim/pet limits, `/feed` `/heal` `/craft` `/enderchest` |
| Money tokens | `/moneytoken create <amount> [count] [days]` (admin), players `/redeem <code>` — one use, expiry, anti-bruteforce |
| Teams | `/team create <name> <tag>` — invites, colors, leader/co-leader, `!` team chat, death alerts |
| Duels | `/duel <player>` — arena 1v1, inventory backup + restore, freeze countdown, quit-safe |
| HUD | Action bar: name, rank, playtime, money, kills, online count, Dhaka clock — `/sb` to toggle |
| Playtime | Tracked daily (Dhaka days), `/playtime [player]` — today / week / month / all |
| Salah | Prayer-time titles (Dhaka times), Jummah replaces Dhuhr on Friday — `/salah list`, `/salah set` (admin) |

## Quick install
1. Install **Paper 26.2 or newer** (Java 25 required).
2. Put `DABREAKR-SMP.jar` into the server's `plugins/` folder.
3. For Bedrock cross-play also put the **Geyser-Spigot** and **Floodgate** jars in `plugins/`.
4. Restart. Configure `plugins/DabreakrSMP/config.yml` (duel arena coordinates, salah times, starter money).

*Rank gear menu, duels kits/spectate, images, tags, effect shop, lobby and the remaining Bedrock-pack features are being ported — this jar updates as each module lands.*
