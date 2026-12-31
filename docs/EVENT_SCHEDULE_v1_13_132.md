# Bengal Titan event — automatic schedule (v1.13.132)

The event opens and closes itself. No operator has to be online.

| | |
|---|---|
| Opens | **1 January, 12:00 am** (`WEB-0` = 00:00) |
| Closes | **3 January, 12:00 am** (`WEB-1` = 00:00) |
| Time zone | **UTC+6 (Dhaka)** — fixed, Bangladesh has no daylight saving |
| Repeats | every year (`SCHED.YEAR = 0`); set e.g. `2027` to lock it to one year |

While the event is ON: cage lock, rewards live ($100,000 + permanent Bengal Titan pet for a clean run,
money only for one death, nothing for two or more, unlimited retries, max 1 death counts per fight).
While it is OFF: practice mode, no rewards, players can walk out of the cage.

## What it does on its own
* checks the clock **once a second**, flips the mode exactly on the boundaries
* re-syncs on every server start — a restart in the middle of the event comes back with the event **ON**
* shouts a heads-up **1 hour** and **10 minutes** before it opens and before it closes, then
  "EVENT IS LIVE" / "EVENT HAS ENDED"
* ends any fight still running at the close
* opens the gates (`cfg.closed = false`) at the start, so a stale `/titan off` cannot block the event
* wipes the reward claim list at the start (`RESET_REWARDS_ON_START`), so it can be won again each year
* an operator `/dabevent titan off` **during** the event is respected until the event ends

## Commands
```
/dabevent schedule     window, next start/end, whether it is automatic
/dabevent status       also shows the schedule line
/dabevent titan on|off manual override
```

## Tuning — `scripts/titan/schedule.js`
```js
export const SCHED = {
  ENABLED: true,                       // false = schedule ignored
  OFFSET_MINUTES: 360,                 // UTC+6
  START: { month: 1, day: 1, hour: 0, minute: 0 },
  END:   { month: 1, day: 3, hour: 0, minute: 0 },
  YEAR: 0,                             // 0 = every year, 2027 = that year only
  WARN_MINUTES: [ 60, 10 ],
  RESET_REWARDS_ON_START: true,
};
```
A shorter event is a one-line edit — e.g. `END: { month: 1, day: 2, hour: 0, minute: 0 }` for a 24-hour
event. Nothing else needs to change.

## Verified on the test rig
| Clock (UTC+6) | Verdict |
|---|---|
| 2026-12-31 23:59:59 | OUT |
| 2027-01-01 00:00:00 | **IN** (mode flipped on) |
| 2027-01-02 12:00:00 | IN (no change) |
| 2027-01-02 23:59:59 | IN |
| 2027-01-03 00:00:00 | **OUT** (mode flipped off, running fight ended) |

Also proved: operator `off` mid-event stayed off, operator `on` re-opened it, 78 commands registered,
0 failed, 0 content errors.
