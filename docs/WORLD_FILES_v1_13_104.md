# World files + packs — v1.13.104

Four files, ready to upload.

## 1. The two packs (import these into Minecraft)

| File | What it is | Pack ID inside |
|---|---|---|
| `DABREAKR_SMP_BP_v1_13_104.mcpack` | behavior pack only — 404,596 B, md5 `d033ebedb38328d1bc8fffbc53f6767f` | `e8783401-b92e-4f34-a5f0-5ec5671027e1` v **1.9.88** |
| `Dabreakr_Pets_RP_v1_13_104.mcpack` | resource pack only — 969,154 B, md5 `f03dffe80453f1d9a155360ce51ae8cb` | `08a13c77-f4ea-41cf-a921-6db17bc982e3` v **1.0.24** |

Both have `manifest.json` at the root of the zip (that is what makes them `.mcpack`s).
`manifest.json` for the BP is verified to carry the **original** pack id `…5ec5671027e1`, the one your world already has — so these replace the pack in place instead of appearing as a second, separate pack.
If you prefer one file, the combined `DABREAKR_SMP_v1_13_104.mcaddon` (1,384,994 B) installs both at once.

## 2. The two world files (only if you want to edit the world by hand)

| File | Use |
|---|---|
| `world_behavior_packs.json` | your existing 12 behavior packs, with our entry changed from `…5ec5671027e1 @ 1.9.78` to `…5ec5671027e1 @ 1.9.88`. All other entries untouched, same order. |
| `world_resource_packs.json` | your existing 3 resource packs, with Dabreakr Pets changed from `08a13c77… @ 1.0.16` to `08a13c77… @ 1.0.24`. |

Drop them into the world folder, replacing the two files with the same names:

```
com.mojang/minecraftWorlds/<YourWorld>/
    world_behavior_packs.json
    world_resource_packs.json
```

Do this with the world **closed** (and preferably with the world backed up). If the plain world settings already show the pack at 1.9.88 after importing the `.mcpack`s, you do not need these two files at all — Minecraft rewrites them itself.

## 3. What to remove first

Delete any installed copies carrying these IDs — they are the leftovers that made the new builds invisible:

```
e8783401-b92e-4f34-a5f0-5ec5681027e1   (v84)
e8783401-b92e-4f34-a5f0-5ec5691027e1   (v85)
e8783401-b92e-4f34-a5f0-5ec5701027e1   (v86)
e8783401-b92e-4f34-a5f0-5ec5711027e1   (v87)
e8783401-b92e-4f34-a5f0-5ec5721027e1   (v88, and everything I shipped v95–v103)
```

Keep only `e8783401-b92e-4f34-a5f0-5ec5671027e1`.

## 4. After installing

Join and check, in this order:

1. `/pet version` → must print **1.13.104**
2. Content log shows:
   ```
   [DABREAKR] boot marker: diag loaded
   [DABREAKR] v1.13.104 modules: … commands: 67 | failed: 0
   [Guard] anti-cheat armed: 24 staff-only, 27 no-advantage commands, titan teleport lock on
   ```
3. `/daeventset` → the TITAN EVENT SETUP menu opens
4. Statues are 1 block tall, the allay flaps (no spinning), the Titans breathe/sway in place

World data is untouched: money, homes, ranks, clans, saved event points and the Titan reward history all live in the world's saved data and are read by the same pack ID you already had.
