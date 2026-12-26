# Vibrant Visuals — what was verified and what was not (v1.13.110)

## Straight answer

For v1.13.106 I verified the **requirements**, not the **pixels**. What was proven then:

- the RP manifest carries `"capabilities": ["pbr"]` inside the shipped archive (a pack without it
  forces the client's graphics mode down, which is exactly what was happening before),
- `min_engine_version` `[1,26,50]` is above the 1.21.120 that the capability needs,
- 38 texture sets ship in the pack and all parse,
- the dedicated server loads the pack with 0 content-log errors.

What was **not** proven: that Vibrant Visuals actually renders on a player's screen. That needs a
real client with a capable GPU; a dedicated server never draws anything, so I cannot see it from
here. I said so at the time, but I should have chased the server-side blocker then — it turned
out to be the more likely problem.

## The real blocker: a server property that defaults to ON

`server.properties`:

```properties
disable-client-vibrant-visuals=false
```

Microsoft's own reference for this key says **Default: true** — "If true, the server will tell
clients to use the next best available graphics setting instead of Vibrant Visuals."

So a dedicated server forces every client off Vibrant Visuals unless the host sets the key to
`false` on purpose. A missing line, or a commented-out `#disable-client-vibrant-visuals=true`, is
**not** neutral — commented out means the default applies, and the default is true. My v1.13.106
guide said the opposite. That is corrected here.

This is also the one thing no add-on can fix for you: the pack cannot change `server.properties`.
Check your host's panel/file for that key. On the test server the key is real and accepted — BDS
prints its own dump:

```
Contents of server.properties: { ... "disable-client-vibrant-visuals":"false", ... }
```

## How to check it from inside the game now

New command:

```
/vv
```

It reads `Player.graphicsMode` — the script API's view of the switch in the player's own video
settings — and answers:

| Answer | Meaning |
| --- | --- |
| `Deferred` | Vibrant Visuals is running (VV replaced the Deferred Technical Preview, so this is the value a VV client reports) |
| `RayTraced` | ray tracing is running instead |
| `Fancy` | VV is off, most effects on |
| `Simple` | VV is off, most effects off |

If it says Fancy or Simple, it also prints the three things that force VV off: the client's own
video setting, the server property above, and any other active resource pack missing `pbr`.

Verified on the test server: the command registers cleanly and the API answers — the headless
test client reports `Fancy`, which is correct for a client that does no rendering.

## Order to check things in

1. `/vv` — get the truth about the client before touching anything else.
2. Client: Settings → Video → Graphics Mode → Vibrant Visuals (from the main menu; in-world needs
   "Allow In-Game Graphics Mode Switching").
3. Host: `disable-client-vibrant-visuals=false` in `server.properties`, then restart the server.
4. Resource packs: ours has had `pbr` since v1.13.106; any other active pack without it re-locks
   the setting.
5. Device: DX12-class hardware on Windows; not available on Switch, ChromeOS, Fire or old phones.
