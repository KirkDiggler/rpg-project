# 2 · The gate opens during a handoff

[Reading guide](README.md) · [← Placement](placement.md) · [The life of a game →](lifetime.md)

Alice opens the gate on A. Bob is watching from B. The gate is visible to him, but the guard’s private knowledge is not. A disappears before Alice receives her reply.

**Moving the game, recovering the action and reconnecting the audience are three different jobs.**

## A cold handoff, from the players’ seats

```mermaid
sequenceDiagram
    participant Alice
    participant A as Server A
    participant Store as Authoritative store
    participant B as Server B
    participant Bob
    Alice->>A: Open the gate
    A->>Store: Save gate change and its recorded consequences
    Store-->>A: Committed
    Note over A: A fails before replying or notifying Bob
    B->>Store: Establish right to proceed and load committed state
    B->>Store: Recover what Bob missed from his last complete delivery
    B-->>Bob: Gate opens, without hidden information
    Alice->>B: Reconnect with uncertain outcome
    B-->>Alice: Reconcile the action before allowing a retry
```

This is a recovery scenario to judge proposals against, not a promise the current stack already makes. B can reconstruct the gate from the checkpoint. That does **not** tell B whether Alice’s next message is a retry or a new command. Opening an already-open gate may look harmless; spending a spell slot twice is not.

| Failure point | What survives | What a player needs |
|---|---|---|
| Before the save | Previous committed world | No invented success. Reconcile before retrying if the outcome is uncertain. |
| After the save, before the reply | New world, possibly no client acknowledgement | Recover the outcome by durable command identity, or explicitly resynchronise rather than blindly resend. |
| After one paced step, before the next | The last committed boundary | Recover the pending choice or show a clear stop. Do not invent the rest of a walk or skip a reaction. |
| Bob’s stream stays on the old process | A valid connection can still be silent | Detect the move, catch up and resume live delivery without a gap. |
| A returns after B takes over | Two processes may believe they can act | Reject obsolete writes in the store, even if A never heard it lost the game. |

## Why a matching version is not always enough

Suppose the old world and a new world both have the same session ID and revision 1. A still has the old world. The store reports 1. **Both the freshness check and the final conditional save can agree on the wrong world.** The [mixed-writer experiment](https://github.com/KirkDiggler/rpg-project/issues/927#issuecomment-7849360167) reproduces that sequence at the repository boundary. The normal lobby generates UUIDs; the experiment deliberately reuses an ID.

Candidate protections address different failures:

| Protection | What it buys | Where it stops |
|---|---|---|
| Keep revisions increasing across expiry | A later incarnation cannot issue the same revision while the counter survives. | An older writer can bypass the counter. Restoring an older store can rewind it. |
| Give each launch a unique incarnation ID and check it with the revision | Separates two lives of the same game without one global counter. | Every write path needs to enforce the pair. Restoring the same incarnation also restores its old tokens. |
| Fence an owner with a new grant on takeover | A delayed former owner cannot write after a new grant takes effect. | The grant must be checked atomically at save. A timer or routing entry alone is insufficient. |
| Isolate incompatible writers during rollout and restore | Lets us retire obsolete writers and discard warm copies before reuse. | Requires an enforceable deployment and rollback procedure, not just a default setting. |

A useful deployment thought experiment: install compatible writers with reuse off, establish that no incompatible process can still save, then enable reuse. Reverse that order before a downgrade. A store restore also needs a barrier against surviving processes and in-flight writes. The question is who enforces those barriers when a node is unreachable.

## How much of a transfer do we need?

| Strategy | What moves | Cost the player might notice |
|---|---|---|
| Cold recovery | B reads the checkpoint and rebuilds. | First action pays the reload. Works after a crash. |
| Graceful drain | A stops accepting new commands, finishes at a safe boundary and gives up authority. | A short pause. A crash still needs cold recovery. |
| Prewarm | B prepares immutable site data before takeover. | Less cold work; mutable state still needs validation. |
| Direct handoff | A sends a serialised snapshot to B, tied to a committed revision. | More protocol and compatibility work. B still needs a crash fallback. |
| Hot standby | B continuously follows committed changes. | Extra memory and traffic even when nobody moves. Promotion still needs fencing. |

Compare cold recovery and draining first. Direct transfer earns its place only if measured cold recovery is too disruptive. No approach makes an existing browser connection move between processes by itself.

## Why Bob matters even when no server crashes

The API’s [session wiring](https://github.com/KirkDiggler/rpg-api/blob/dev/internal/orchestrators/session/orchestrator.go) defaults to a process-local locker and creates a local [act broker](https://github.com/KirkDiggler/rpg-api/blob/dev/internal/orchestrators/session/act_broker.go). A conditional save protects the checkpoint, not an entire multi-commit operation. A local publish does not wake Bob on B.

Three delivery options are worth comparing:

- **Reconnect to the game’s process.** Simple steady state. When placement changes, deliberately end or redirect old streams and recover from the last complete delivery.
- **Send a cross-process wake-up.** B learns that the game advanced and asks for Bob’s authorised catch-up. A lost wake-up needs a repair path even if the socket stays open.
- **Relay a durable stream.** API processes can keep their sockets and resume consumption. This adds retention, ordering, duplicate handling and slow-consumer policy.

The [story stream](https://github.com/KirkDiggler/rpg-api/blob/dev/internal/handlers/dnd5e/session/v1alpha2/stream_events.go) is the starting point for catch-up. Bob’s cursor concerns his complete delivery units, not a public counter of everything happening behind closed doors.

[Next: What changes when everyone logs out? →](lifetime.md)
