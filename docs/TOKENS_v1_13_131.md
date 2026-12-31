# Item tokens — v1.13.131

Package items into a claimable token, hand the token over, the receiver redeems it.

## How it works
A token is a `minecraft:paper` item with a 6-character code (no I/L/O/0/1 — they get read out loud).
When you create one, **the items leave your inventory** and are stored in the token, so the giver pays
up front and nothing can be duplicated.

| Who | What they can make |
|---|---|
| Players | **one-time** tokens (1 claim). The code dies on claim and the paper is consumed. Max 3 live tokens. |
| Staff | **multi-claim** tokens: 1–100 claims, plus an optional "each player may claim it only once". |

## Commands
```
/token                  menu: create, claim, my tokens
/token claim [code]     claim the token in your hand, or by code
/token list             your live tokens (staff: every token)
/token item <code>      another copy of the token item (owner or staff)
/token info <code>      contents and claims left
/token delete <code>    delete a token (owner or staff) - items inside go with it
```

## Creating
* **Everything in my inventory** — packages every stack you carry.
* **Choose items (toggles)** — one toggle per item kind (default on), then a confirm screen.
* Items that are themselves tokens are skipped, so tokens cannot nest.
* Enchanted gear keeps enchantments, durability, lore, name, potions, dye and dynamic properties —
  the token stores the same records the inventory backup uses.
* Claiming is blocked during duels and Titan fights (same rule as `/giveitems`).

## Storage
Each token lives in its own world dynamic property `dab:token:<code>`; `dab:index:tokens` is a light
index of codes. A full inventory of enchanted gear therefore cannot hit a single-property size limit.

## Verified on the test rig
* whole-inventory token: 6 stacks out, 6 stacks back, paper consumed, code deleted
* toggle token: 2 of 6 kinds selected → exactly those 2 left the inventory
* staff token, 3 claims: 15 diamonds over 3 claims, token deleted itself after the last one
* `/token` menu opens with 4 buttons; 78 commands registered, 0 failed
