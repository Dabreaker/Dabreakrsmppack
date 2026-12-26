# Java food values — v1.13.109

## What was wrong

Two mistakes in my saturation model, both of which made saturation worth almost nothing:

1. **The bar was capped at 5.** Java's saturation is on the *same 0-20 scale as hunger*, and
   eating caps it at your food level — not at 5. With a cap of 5 and 1.5 spent per healed HP,
   a bar full of saturation paid for barely three hearts, then it was gone.
2. **Every food gave a flat generic amount** instead of its own value. Java restores
   `nutrition x saturation modifier x 2` per food, which for cooked beef is 12.8 — two and a
   half times the old hard cap.

## What it does now

`scripts/ext/javasaturation/foods.js` holds the Java numbers for 41 foods. When an item
finishes being used (`world.afterEvents.itemCompleteUse`), the pack:

- adds the Java nutrition to food (capped at 20),
- adds the Java saturation, capped at the new food level, exactly like Java's `FoodData.eat`,
- pushes both values straight into the engine, so Bedrock's own (different) numbers never show,
- locks the engine copy for 10 ticks so a late write cannot undo it.

Saturation is then spent at Java's rate: 4.0 exhaustion burns 1 point, and every regenerated HP
costs 6 exhaustion (1.5 saturation).

## Every food, with what it is worth

| Food | Hunger restored | Saturation added | Fast regen it pays for |
| --- | --- | --- | --- |
| milk_bucket | 0 | 0.0 | 0.0 HP |
| tropical_fish | 1 | 0.2 | 0.1 HP |
| pufferfish | 1 | 0.2 | 0.1 HP |
| cookie | 2 | 0.4 | 0.3 HP |
| cod | 2 | 0.4 | 0.3 HP |
| salmon | 2 | 0.4 | 0.3 HP |
| sweet_berries | 2 | 0.4 | 0.3 HP |
| glow_berries | 2 | 0.4 | 0.3 HP |
| potato | 1 | 0.6 | 0.4 HP |
| dried_kelp | 1 | 0.6 | 0.4 HP |
| rotten_flesh | 4 | 0.8 | 0.5 HP |
| chicken | 2 | 1.2 | 0.8 HP |
| mutton | 2 | 1.2 | 0.8 HP |
| poisonous_potato | 2 | 1.2 | 0.8 HP |
| beetroot | 1 | 1.2 | 0.8 HP |
| melon_slice | 2 | 1.2 | 0.8 HP |
| honey_bottle | 6 | 1.2 | 0.8 HP |
| porkchop | 3 | 1.8 | 1.2 HP |
| beef | 3 | 1.8 | 1.2 HP |
| rabbit | 3 | 1.8 | 1.2 HP |
| apple | 4 | 2.4 | 1.6 HP |
| chorus_fruit | 4 | 2.4 | 1.6 HP |
| spider_eye | 2 | 3.2 | 2.1 HP |
| carrot | 3 | 3.6 | 2.4 HP |
| pumpkin_pie | 8 | 4.8 | 3.2 HP |
| bread | 5 | 6.0 | 4.0 HP |
| cooked_rabbit | 5 | 6.0 | 4.0 HP |
| cooked_cod | 5 | 6.0 | 4.0 HP |
| baked_potato | 5 | 6.0 | 4.0 HP |
| cooked_chicken | 6 | 7.2 | 4.8 HP |
| beetroot_soup | 6 | 7.2 | 4.8 HP |
| mushroom_stew | 6 | 7.2 | 4.8 HP |
| suspicious_stew | 6 | 7.2 | 4.8 HP |
| golden_apple | 4 | 9.6 | 6.4 HP |
| enchanted_golden_apple | 4 | 9.6 | 6.4 HP |
| cooked_mutton | 6 | 9.6 | 6.4 HP |
| cooked_salmon | 6 | 9.6 | 6.4 HP |
| rabbit_stew | 10 | 12.0 | 8.0 HP |
| cooked_porkchop | 8 | 12.8 | 8.5 HP |
| cooked_beef | 8 | 12.8 | 8.5 HP |
| golden_carrot | 6 | 14.4 | 9.6 HP |


*"Fast regen it pays for" is saturation / 1.5 — the HP a full bar of that food can heal before
the bar is empty and you drop to the 80-tick slow rate.*

## Verified

Node unit tests (`node tools/test_javasaturation.mjs`, 19 checks): full 20-point bar heals 1 HP
per 10 ticks, saturation capped by the food level after eating, cooked beef = 12.8, apple = 2.4,
golden carrot = 14.4, and one cooked beef pays for 9 heals rather than 2.

Live on the dedicated server (`scriptevent t:audit eatjava <Player>`, using the same `eatItem()`
the hunger event calls):

```
cooked_beef   -> engine food 20, saturation 17.8, healed 10 HP in 100 ticks
apple         -> saturation  4.2, healed  3 HP in 100 ticks
golden_carrot -> saturation 14.4, healed 10 HP in 100 ticks
[Dabreakr JavaSaturation] java food values confirmed
  (minecraft:cooked_beef: +8 food, +12.8 saturation, bar 5.0 -> 17.8 of 20)
```

The `itemCompleteUse` subscription registered without the fallback warning, so the real eating
path is live on this API version.
