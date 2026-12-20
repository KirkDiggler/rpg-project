# Live playback

## Shape

```mermaid
flowchart LR
    A[One seat's ordered Acts] --> D[Director]
    D -->|Append cues and dependencies| T[Live timeline]
    T -->|Ready cues| R[Renderers]
    R -->|Report markers and completion| P[Playhead]
    P -->|Satisfied dependencies| T
    T -->|Entries and source identities| I[Read-only inspector]
    P -->|Progress and reasons| I
```

## Law

**R1 · The director writes ahead.** It translates the seat's existing [linked Acts](../event-stream/design.md) into presentation cues as they arrive. It preserves delivered order and causal links without requiring the whole action up front. It decides timing relationships, never game outcomes, visibility or command authority.

**R2 · The timeline is a game-independent buffer.** A cue names one playback instance and carries an opaque payload. A marker names a point on that instance. A dependency names a marker to wait for. The playhead records progress across cues, not elapsed time. A cue becomes ready once all its dependencies hold; unrelated cues can progress independently.

**R3 · Renderers report progress.** A marker releases every waiting consumer once. A late consumer of a reached marker is immediately eligible without replaying the producer. Completion is a marker, not evidence that every intermediate marker occurred. A stale, duplicate or replay report cannot advance live playback.

**R4 · The inspector observes the same output.** It reads cue origins, dependencies, progress and release or bypass reasons. It neither schedules cues nor requires a second event feed.

**R5 · Playback is local to a seat.** Delivery and command authority stay current. New snapshots cannot expose pending consequences on any presentation surface. Changing seat invalidates old playback; catch-up restores current facts without performing old cues. Skips and renderer failures have bounded exits distinct from rendered completion. No exit answers a player choice.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| R1 | settled | Linked Acts into a continuously written timeline | KirkDiggler | 2026-12-19 |
| R2 | settled | Game-independent cues, markers, dependencies and logical playhead | KirkDiggler | 2026-12-19 |
| R3 | settled | Progress from playback, including late consumers | KirkDiggler | 2026-12-19 |
| R4 | settled | Read-only inspection of the director's output and playback | KirkDiggler | 2026-12-19 |
| R5 | settled | Web presentation constraints from [web #1632](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1632) | [Web brief](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1632) | 2026-12-19 |
| R6 | deferred-until-web-trace | Ownership of presented state | KirkDiggler | 2026-12-19 |

## Open

**R6.** Which component keeps a newer snapshot from painting a held consequence: a shared projection or the rendering paths using timeline progress? Trace the first painted frame of a floor discovery and a lethal attack before assigning ownership.
