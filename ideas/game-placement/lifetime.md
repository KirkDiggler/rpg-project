# 3 · The life of a game

[Reading guide](README.md) · [← The gate opens during a handoff](handoff.md)

It’s Thursday. Alice and Bob leave the keep with a guard halfway through his patrol. They return next Thursday. **Where should the guard be?**

A week of real time can mean no game time, a few scheduled changes, or a week of simulation. Each leads to different infrastructure. None requires keeping an idle browser connection open.

## Three versions of Thursday

### The saved table

The guard is exactly where the group left him. If a reaction was pending, the right player still has that choice. The process can discard the game once durable state captures everything needed to resume. The next visit can land on any eligible process.

The difficult part is retention, not routing: a week-long absence requires a recoverable session, seats, characters, content version, world and history for at least that long. An in-memory cache is not a save slot. The current short-lived Redis records should not be mistaken for a campaign archive.

### The world with appointments

The group returns to find that the ball has ended and the night watch is on duty. Nobody needed to walk every guard through every intervening hex. The game advances according to authored rules about what may happen offscreen.

A scheduler could wake the game for due events, or the next visit could resolve elapsed time. That needs a policy for missed deadlines, ordering, retries and choices requiring a player. Skipping simulation is valid only where the game’s rules permit it. A scheduler cannot decide to skip a pursuit merely because it is expensive.

### The shared living world

Alice logs out. Bob stays. Another party enters through the prison and raises the alarm. When Alice returns, the gate has closed for a reason she may not know.

The game needs one coherent account of the gate, but **not one shared account of what everyone knows**. A game worker becomes attractive when activity is independent of any one connection. Even here, the world could sleep once the last party leaves and no work is due.

## What belongs together?

Suppose two parties belong to the same guild. One is bargaining in the ballroom; the other is breaking someone out of prison. If the prison alarm interrupts the bargain immediately, both actions affect the same simulation. If they are playing separate copies of the keep, a shared guild name is a poor reason to serialize their turns.

| Routing key | Natural fit | Problem to test |
|---|---|---|
| Player | Personal profile and preferences | The party scatters across processes. |
| Party | A group travelling together | Splits, joins and spectators can cross that boundary. |
| Session / encounter | One shared clock, initiative order and set of consequences | What crosses a transition to the next encounter? |
| Campaign | A continuous adventure across sites | Independent tables may contend unnecessarily. |
| Guild | Shared resources and related games | One large guild can overload a process. |
| World | Many parties affecting the same physical place | One busy world may eventually exceed a single worker. |

One possibility is to prefer the same server for related guild games while ordering each independent session separately. Shared character or inventory changes would still need their own coordination. Placing two games together does not settle which one can spend the last guild coin.

## What would change the recommendation?

| Observation | What it would make worth exploring |
|---|---|
| Alternating players repeatedly invalidate each other’s warm copies | Route commands and live streams by session; compare hit rate with random routing. |
| One rollout moves many warm games at once | Drain gradually, prewarm sites and measure the slowest reconnects, not just the median. |
| Coordinating continuations and subscribers dominates complexity | Compare a single fenced command owner with a shared operation guard and distributed notifications. |
| A few expensive games overload one process while others are idle | Capacity-aware placement or a directory override before splitting any game. |
| Many games require work while disconnected | Compare scheduled wake-ups with a dedicated worker pool. |
| One game alone exceeds a worker’s budget | Profile the simulation before partitioning it; test cross-boundary sight, pursuit and reaction ordering. |

## A useful playtest for the architecture

Four players enter the keep on two API processes. One opens the gate; another can see it; a third cannot; the fourth has a reaction pending. Drain the preferred server at a committed boundary. Then repeat with a crash instead of a drain.

Look for one gate change, no repeated cost, no missing or invented reaction, no disclosure to the hidden observer, and a clear path back into play. Record time until each player can act again, how much the replacement loads, and whether the old server can still write. Repeat with unrelated games on the same machines to see who else pays for the move.

The question to bring back to the table is not how long a process should live. **What do we want to be different in the keep when the players return, and whose actions could have changed it?**

[Back to the reading guide](README.md)
