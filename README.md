# DABREAKR SMP (all-in-one)

Bedrock add-on: economy & shop, ranks, homes/teleports, teams, auction house, pets, PvP duels,
login lobby, the **statue manager** (`/statues`), per-player **play modes** (`/modes`: Peaceful / Normal), the **Titan boss event** (cages, kit, rewards, story, warps) the **PvP arena statues** (enter / fight / back) **item tokens** (`/token`) and the self-running **Bengal Titan event** (1 Jan 00:00 → 3 Jan 00:00).

**Current build: v1.13.133** — `DABREAKR_SMP_v1_13_131.mcaddon`

---

## Pack IDs — read this before building

| Pack | UUID | Current version |
|---|---|---|
| Behavior pack | `e8783401-b92e-4f34-a5f0-5ec5671027e1` | `1.9.117` |
| Resource pack (Dabreakr Pets) | `08a13c77-f4ea-41cf-a921-6db17bc982e3` | `1.0.30` |

**These UUIDs must never change.** Worlds pin their pack list to the UUID; if it changes, Minecraft sees a
different pack, keeps running the old one, and no new code loads (that is exactly what happened in
v1.13.95 – v1.13.103, which were accidentally shipped under `…5ec5721027e1`). Only the *version numbers* go up.

Known bad IDs from older builds — delete these if they are installed:
`…5ec5681027e1`, `…5ec5691027e1`, `…5ec5701027e1`, `…5ec5711027e1`, `…5ec5721027e1`.

---

## Install

1. Import `DABREAKR_SMP_v1_13_123.mcaddon` (both packs at once), **or** the two separate files
   `DABREAKR_SMP_BP_v1_13_123.mcpack` + `Dabreakr_Pets_RP_v1_13_123.mcpack`.
2. World settings → activate **both** packs (behavior + resource).
3. Join and check: `/pet version` → `1.13.123`; content log shows
   `[DABREAKR] v1.13.123 modules: … titan-event, modes, statues | commands: 71 | failed: 0` and `[Guard] anti-cheat armed …`.

If a world still refuses to pick the pack up, `world_behavior_packs.json` and `world_resource_packs.json`
in this repo are ready to drop into `com.mojang/minecraftWorlds/<world>/` (world closed).

---

## Files

| Path | Content |
|---|---|
| `DABREAKR_SMP_v1_13_123.mcaddon` | both packs in one file |
| `DABREAKR_SMP_BP_v1_13_123.mcpack` / `Dabreakr_Pets_RP_v1_13_123.mcpack` | behavior / resource pack separately |
| `world_behavior_packs.json`, `world_resource_packs.json` | world pack lists pointing at the correct IDs + versions |
| `docs/MODES_v1_13_123.md` | `/modes`: Peaceful (default) or Normal PvP, and how the block is enforced |
| `docs/STATUES_v1_13_111.md` | the statue manager (`/statues`), the four statue kinds, facings, newcomer lobby |
| `docs/VIBRANT_VISUALS_VERIFY_v1_13_110.md` | /vv, and the server property that blocks VV by default |
| `docs/JAVA_FOOD_VALUES_v1_13_109.md` | every food with its Java hunger + saturation |
| `docs/HUNGER_GLOW_v1_13_108.md` | glowing hunger bar + why pips cannot count saturation |
| `docs/SATURATION_HUD_v1_13_107.md` | the drumstick row on the bottom bar |
| `docs/VIBRANT_VISUALS_v1_13_106.md` | Vibrant Visuals: why it was off and how to switch it on |
| `docs/WORLD_FILES_v1_13_104.md` | install & pack-ID walkthrough |
| `docs/HOW_TO_SETUP_TITAN_v1_13_101.md` | Titan event setup via the `/daeventset` menu |
| `docs/ANTICHEAT_v1_13_99.md` | command guard reference (what is staff-only / blocked in fights) |
| `docs/HOW_TO_TEST_TITAN_v1_13_98.md`, `docs/HOW_TO_TEST_v1_13_98.md` | fight mechanics + full test walkthrough (still valid) |
| `paper-plugin/` | Java-side helper (unrelated to the Bedrock pack) |

## File naming

Each build ships three files with the same version number: `DABREAKR_SMP_vX.mcaddon` (both packs),
`DABREAKR_SMP_BP_vX.mcpack` (behavior pack only) and `Dabreakr_Pets_RP_vX.mcpack` (resource pack only).
When a build only touches one side, the other side is still republished under that build number, so the
three files always match. Check the manifest inside the file for the real pack version.

## Version history

Full notes: `DABREAKR_SMP_BP/CHANGELOG.txt` inside the pack.
Latest: **v1.13.123** `/modes` — Peaceful (default) or Normal PvP per player · v1.13.111 statue manager — `/statues` (add / edit / facing / remove), player statue → world spawn, white-allay "server features" statue → `/dabreakr`, newcomer spawn lobby · v1.13.110 `/vv` graphics check + the BDS property that silently blocks Vibrant Visuals · v1.13.109 Java saturation scale (0-20) + Java food values · v1.13.108 glowing hunger bar · v1.13.107 visible saturation row (Java-style drumsticks that shake and flash) · v1.13.106 Vibrant Visuals fix (pbr capability + texture sets) · v1.13.105 Java saturation & hunger (real exhaustion, saturation drain, fast/slow/no regen, starvation) · v1.13.104 pack-ID fix · v1.13.103 boot diagnostics · v1.13.102 statues never spin ·
v1.13.101 `/daeventset` menu · v1.13.100 cage exit no longer ends the match + 1-block statues ·
v1.13.99 command anti-cheat, kit vanishes on death, one Titan reward per player.
