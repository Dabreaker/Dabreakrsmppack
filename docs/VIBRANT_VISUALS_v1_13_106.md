# Vibrant Visuals on a server — v1.13.106

## Why it was not working

A resource pack that does **not** declare the `pbr` capability in its manifest forces
Minecraft to drop the graphics mode to *Fancy* or lower. While such a pack is applied the
**Vibrant Visuals** entry is greyed out — the server can be perfectly fine and the player's
device can be perfectly fine, and it still refuses to turn on.

Dabreakr Pets (RP) had no `capabilities` array at all, so every player who applied the pack
was silently locked out of Vibrant Visuals. That is fixed in v1.13.106.

## What changed in v1.13.106

| Change | Why |
| --- | --- |
| `"capabilities": ["pbr"]` in the RP manifest | unlocks Vibrant Visuals while the pack is on |
| `min_engine_version` already `[1, 26, 50]` | the capability needs 1.21.120 or newer — fine |
| 34 texture sets for glass / glass panes / tinted glass | under Vibrant Visuals the game's own texture set wins over a bare colour texture, which would have quietly reverted the transparent glass to vanilla |
| texture sets for galaxy fox, cloud creeper, bengal titan | they now react to the new lighting — fox and creeper get a soft emissive glow instead of rendering flat |
| RP `1.0.25`, BP `1.9.90` | pack ids unchanged |

## Install / enable checklist

1. Import `DABREAKR_SMP_v1_13_106.mcaddon` (or the two `.mcpack` files) and apply the packs
   to the world. If you keep an old copy of the pack installed, delete the **1.0.24** RP entry
   so the game cannot fall back to it.
2. Leave the world. Graphics mode can only be changed from the main menu: **Settings → Video →
   Graphics Mode → Vibrant Visuals**. If it is greyed out there, nothing else will help.
3. Turn on **Allow In-Game Graphics Mode Switching** in video settings if you want to change it
   while playing.
4. Check the device: Vibrant Visuals needs DirectX 12-class hardware on Windows, and is not
   available on Nintendo Switch, ChromeOS, Amazon Fire or older phones.
5. On the server host, `server.properties` must contain **`disable-client-vibrant-visuals=false`**.
   The key's default is `true`, so a missing line or a commented-out `#disable-client-vibrant-visuals=true`
   still means Vibrant Visuals is forced off for every client. This is wrong in the original
   version of this guide — see `docs/VIBRANT_VISUALS_VERIFY_v1_13_110.md`.
6. Any *other* resource pack still applied to the world or in Global Resources that lacks
   `pbr` will lock Vibrant Visuals again. Disable the others one at a time to find a culprit —
   our pack is no longer one of them.

## What to expect once it is on

- Sky, sun/moon direction, shadows, volumetric fog and water reflections follow vanilla
  Vibrant Visuals — this pack does not override lighting.
- Glass keeps its transparent look (it now has texture sets).
- Galaxy fox and Cloud Creeper glow faintly; the Bengal Titan stays matte.

## Honest limit

The `pbr` capability and the texture sets are the documented requirement, and the pack loads
clean on the dedicated server, but the graphics mode itself is a client-side switch — it can
only be confirmed by a player looking at their own video settings in-game.
