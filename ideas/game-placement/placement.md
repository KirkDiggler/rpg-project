# 1 · Placement and ownership

[Reading guide](README.md) · Next: [The gate opens during a handoff →](handoff.md)

Imagine Alice and Bob taking alternating turns. Alice’s browser always reaches A. Bob’s always reaches B. Both servers keep a copy of the keep. Alice moves, so B has to rebuild. Bob acts, so A has to rebuild. **Perfect player stickiness can still produce a cache miss on every turn.**

The useful key is the game they share. The useful distinction is what happens when a request lands somewhere else.

## Six ways to run the same keep

| Model | Where the next action runs | What happens if it reaches B instead of A? | Main cost |
|---|---|---|---|
| Rebuild on demand | Any coordinated process | B loads the checkpoint, just as A would. | Repeated reads, decoding and reconstruction. |
| Validated local copies | Any coordinated process with a current copy | B validates its copy or rebuilds. | Duplicate memory and misses as writers alternate. |
| Affinity plus validated copies | Prefer A for the whole session | B can serve after coordinating and checking freshness. | Routing key, rebalancing and handling split connections. |
| Exclusive session owner | The process holding a valid grant | B forwards, waits or acquires a new grant that invalidates A’s. | Ownership service, expiry, fencing and handoff. |
| Game actors on workers | A command processor for each active game | The API finds the worker; a lost worker requires actor recovery. | Command routing, queue limits, retries and worker operations. |
| Split simulation | Multiple workers for one game | B may own a region, not the whole game. | Cross-region ordering of sight, pursuit, spells and reactions. |

These are combinations, not maturity levels. A single API process can host hundreds of logical queues if capacity permits. A separate worker pool can still checkpoint every action. None of these choices requires simulating an idle world.

## Affinity: a preference, not a permission

```mermaid
flowchart TD
    A[Alice] --> G[Session-aware gateway]
    B[Bob] --> G
    G -->|Keep 123| X[API A: warm keep]
    G -->|Dungeon 456| Y[API B: warm dungeon]
    G -. Keep 123 after failure .-> Y
    X --> R[(Shared checkpoints)]
    Y --> R
```

The gateway needs a trustworthy way to identify the session **before** choosing a backend. A cookie usually identifies a browser. A connection identifies a transport. Neither identifies everyone at the same table. The session carried inside a protobuf request is not automatically available to a load balancer. A routing hint exposed to the proxy would still need checking against the authenticated request; it grants no access.

| Placement mechanism | Why choose it? | What happens when the fleet changes? |
|---|---|---|
| Consistent or rendezvous hashing | No assignment record per game. A shared backend list gives a repeatable preference. | Some games move. Gateways with different lists can temporarily disagree. A hot game can land on a busy node. |
| Session directory | Explicitly place new games, respect capacity, drain a node or move one expensive game. | Stale entries and unavailable lookups need handling. A directory entry alone cannot revoke a writer. |
| Application forwarding | Keep the public connections where they are; forward commands to the preferred process. | Adds a hop and needs bounded retries, loop prevention and a return path for events. |

A directory and hashing can coexist: hash by default, override a handful of hot games. That flexibility is worth its operational cost only if uneven load actually hurts players.

## Ownership: one process orders the game

Under exclusive ownership, A holds a time-limited grant for Keep 123. If A stops responding, B obtains a newer grant before it writes. The store rejects A’s old grant even if A resumes. The grant selects the writer; the checkpoint revision identifies what that writer has committed. They answer different questions.

The attraction is an obvious home for **the whole operation**: the initial action, its paced continuation and the next request waiting behind it. A local queue can enforce that order while its owner is valid. The price is deciding when it is safe to take over, and what happens to unfinished work. Removing a version lookup alone is a weak reason to pay that price.

## Workers: move the simulation, not necessarily the sockets

```mermaid
flowchart LR
    A[Alice] <--> X[API A]
    B[Bob] <--> Y[API B]
    X -->|Command| Q[Keep 123 queue]
    Y -->|Command| Q
    subgraph Worker
      Q --> K[Living encounter]
      Q2[Dungeon 456 queue] --> D[Another encounter]
    end
    K --> S[(Committed state and history)]
    S --> E[Recipient-specific delivery]
    E --> X
    E --> Y
```

An actor is a logical game with an inbox, not a container per party. It can begin inside the API. Separating workers becomes attractive if connection count and simulation cost grow at different rates, or games need scheduled work without connected clients. It adds a command boundary where a caller can time out without knowing whether a command landed.

Splitting **one** keep is a different decision. A guard chasing Alice out of the gatehouse can still see Bob in the courtyard. One spell might affect both regions before either player can react. More independent games justify more workers; they do not by themselves justify splitting one initiative order.

[Next: What if A fails just as the gate opens? →](handoff.md)
