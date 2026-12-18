# Where does the game live?

*An exploration for [Alive, not lagging #879](https://github.com/KirkDiggler/rpg-project/issues/879). No new architecture is selected here.*

Alice opens the gate. Bob is inside the keep, watching. The server that accepted Alice’s action goes away. When Bob acts, **does he see the gate open, can he walk through it, and can the old server still change the answer?**

That’s the test for the architecture. Making Alice’s next request fast is only one part of it.

## Reading guide

| Start here if you’re asking… | Read |
|---|---|
| Can we keep the party together without building a migration service? | [1 · Placement and ownership](placement.md) — six ways to run the keep, from rebuilding on demand to game workers |
| What actually happens when a server disappears or we deploy? | [2 · The gate opens during a handoff](handoff.md) — follow one action, two players and a late writer |
| What if the guild has several parties, or nobody logs in for a week? | [3 · The life of a game](lifetime.md) — what stays alive, what advances and what we pay for |

## Four decisions hiding inside “sticky sessions”

```mermaid
flowchart LR
    P[Players in one game] --> R{Where do requests go?}
    R --> S[Preferred process]
    R -. failover .-> T[Another process]
    S --> F{Whose save may land?}
    T --> F
    F --> C[(Committed world)]
    C --> D[Who needs to hear what?]
    D --> P
```

| Decision | Example | What it cannot guarantee |
|---|---|---|
| **Routing** | Prefer the same process for all requests for one session. | That an old route has stopped receiving traffic. |
| **Residency** | Keep the reconstructed encounter in memory between actions. | That the copy is current. |
| **Authority** | Have the store reject a save based on obsolete state. | That every connected player heard about the accepted save. |
| **Delivery** | Send Bob the committed acts he is entitled to, with a way to catch up. | That a retried action is safe to execute twice. |

A fifth decision cuts across all four: **does game time advance when nobody is playing?** A world can survive for years without occupying a worker for years.

## What the evidence buys us

The [matched movement trials and mixed-writer experiment](https://github.com/KirkDiggler/rpg-project/issues/927#issuecomment-7849360167) support keeping a warm encounter. They also show why a matching number alone can be misleading. The [full-keep lifetime run](https://github.com/KirkDiggler/rpg-project/issues/927#issuecomment-7820993810) shows what happens to store traffic as history grows. Neither measures a fleet of competing games or a live handoff.

The starting point is [Alive, not lagging, R6](https://github.com/KirkDiggler/rpg-project/blob/docs/alive-not-lagging/ideas/alive-not-lagging/design.md): the store is authoritative; exclusive ownership is deferred. [Server at the keep’s scale, R2](../server-at-scale/design.md) describes the coordination boundary. These pages explore alternatives without changing either agreement.

**My starting preference:** investigate session affinity with a disposable warm copy and recovery from committed state. Compare it with one explicit owner if coordinating a whole turn and its subscribers across processes proves harder than moving ownership. Don’t make live memory transfer the price of trying affinity.
