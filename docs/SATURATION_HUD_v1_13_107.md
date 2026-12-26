# Saturation HUD — v1.13.107

The Java saturation model from v1.13.105 was invisible: Bedrock has no saturation bar, so the
only sign it was working was that food dropped slower. The bottom bar now shows it.

![the row](saturation_hud_preview.png)

## What you see

Five drumsticks after the kill counter on the bottom bar:

```
TestSara | ⚑ Member | ◷ 0h 12m | ▣ $120 | ☠ 3 | 🍗🍗🍗🍗🍗
```

| Saturation | Row |
| --- | --- |
| 5.0 | five full drumsticks |
| 3.5 | three full, one half, one empty |
| 1.0 | one full, four empty |
| 0.0 | five empty — slow regen only |

Three behaviours make it readable in play:

1. **It shakes.** While any saturation is left the pips bob up and down, exactly the way Java's
   hunger icons shake while the hidden bar is being spent. Three baked frames, cycled every
   2 ticks.
2. **Burnt points flash.** When a point is spent — a sprint, a jump, a fight, breaking blocks —
   the drumstick that just went flashes bright for 0.6 s. That is the visible half of Java's
   "saturation is paying for this" feedback.
3. **It disappears in creative and spectator**, like Java hides the food bar there.

## How it is built

- `scripts/ext/javasaturation/hud.js` — builds the row from the model's own saturation
  (never from the engine component, which Bedrock does not drain), handles the flash memory
  and the jitter frame.
- `scripts/hud/hud.js` — appends the row to the existing bottom bar and now redraws every
  4 ticks instead of 20 so the shake is smooth. Playtime still counts by timestamp and the
  30 s save moved to its own tick counter.
- `DABREAKR_Pets_RP/font/glyph_E2.png` — 12 icons: full / half / empty / flash, each in
  three vertical frames. Page **E2** maps to U+E200–U+E2FF; vanilla only ships `glyph_E0`
  (controller icons) and `glyph_E1` (misc icons), so this page is free and nothing the game
  already shows is replaced. Rebuild with `python3 tools/make_saturation_glyphs.py`.

## Settings

In `scripts/ext/javasaturation/config.js`:

```js
HUD: {
  SHOW: true,        // draw the row at all
  PIP_COUNT: 5,      // one drumstick per saturation point
  SHAKE: true,       // the Java-style bob
  FLASH_TICKS: 12,   // how long a spent point stays bright
  RENDER: "glyphs",  // "unicode" -> ▰/▱ text fallback if the resource pack is not installed
}
```

`/sb off` hides the whole bottom bar, including the row; `/sb on` brings it back.

## Verified on the dedicated server

`scriptevent t:audit satshow <Player>` drives the model and prints the row:

```
saturation 5.00/5 [full full full full full]  glyphs U+E202 x5
saturation 4.50/5 [full full full full half]  glyphs ... U+E20A
saturation 2.50/5 [full full half empty empty]
saturation 1.00/5 [full empty empty empty empty]
saturation 0.00/5 [empty empty empty empty empty]
after burn 3 -> 2: pip 3 flashes (U+E20B)
bar line: 5 private-use characters, 0 bar errors, 0 content-log errors
```

The icons themselves are drawn by the client from the resource pack, so the exact look is
whatever your resource pack list gives it — the row and its glyph codes are what the server
proves.
