# Following a live timeline

[Playback director #1378](https://github.com/KirkDiggler/rpg-project/issues/1378) · [Design](design.md) · [Brainstorming and encounter experiments](brainstorming.md) · [Act inventory](act-inventory.md)

The director can be writing the end of a fight while the player is still watching the archer walk. The timeline buffers the difference. It takes the story this seat already receives and gives several renderers a common answer to **what can I show now?** It needs neither a new server stream nor a server clock for animations.

## Component shape

```mermaid
flowchart TD
    subgraph Engine
        F[Session fold] --> A[Recipient Acts]
    end
    subgraph Web
        A --> D[Director: movement, perception, combat]
        D --> T[Timeline]
        T -->|Ready| W[Walk renderer]
        T -->|Ready| C[Dice renderer]
        T -->|Released facts| V[Map, HUD, Story and announcements]
        W -->|Landing| P[Playhead]
        C -->|Settlement| P
        P --> T
        T --> I[Inspector]
        P --> I
    end
```

## Ownership and contracts

The engine names below are wire types. The playback names describe roles and values, not a required class hierarchy or a new wire format.

| Component | Owns | Input → output |
|---|---|---|
| Session fold | What this member receives | Recipient record entries → ordered `Act` values |
| Director | Game-specific translation | `Act` envelope and typed body → cues with source references and dependencies |
| Timeline | Buffered entries and readiness | Cue instance, payload and required markers + progress → ready instances |
| Playhead | Which points this playback has reached | Instance-scoped marker or terminal report → progress and reason |
| Renderers | How a cue plays | Ready instance and payload → visible or audible effect and progress reports |
| Inspector | Explaining a moment | Read-only timeline and progress → source, pending dependency, release reason |

The director never reconstructs hidden beats. The timeline never opens a dice payload. The playhead never treats a delay as proof of impact. A renderer reports its own progress without calling another renderer. The inspector can disappear without changing playback.

## Walk one thing through

### A hex around the corner

In the [castle corner example](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1506), the walker reaches `(-6,15)`, `(-6,14)` and `(-7,14)`. The reference seat learns `(-4,10)` at the third landing.

1. The engine folds this seat's movement into `WalkAct.path` and its floor discoveries into `Perception.cells`. A perception interrupts the recipient's walk segment. Another observer can receive one uninterrupted walk.
2. The director follows the ordered entries under the move's `Act.act`. It places the personal discovery at the boundary reached by the preceding movement in this walk. **A segment is not a step.** One segment can contain several landings, and a continuation starts at the preceding endpoint. That repeated cell earns no footstep.
3. The walk renderer reports the landing at `(-7,14)`. The map can now paint the supplied batch containing `(-4,10)`. A footstep sound can use the same marker without knowing about the map. A newer atlas arriving first must not paint that hex on landing two.
4. If the discovery arrives after landing three, the map can paint it immediately. The sound does not play twice. If the route stops short, the requested destination cannot supply the missing landing. A party relay does not become personal discovery.

### A lethal swing

In [web #1632](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1632), the swing follows a walk. The director uses the delivered sequence for that actor; **the walk and the swing need not share an act tag**. One `AttackAct` can contain `roll`, `outcome`, `damage_components` and `damage`. Playback expands that one body into several moments.

| Point reached | What the player can learn |
|---|---|
| Walk finishes | The attack can begin. |
| Attack dice settle | The supplied verdict, or the pending offer if a choice is still open. |
| Relevant damage dice settle | The corresponding damage and HP change. A separately delivered, linked `StateChange.downed` can now release. |

A nonlethal hit has no fall. An early lethal snapshot must not give the answer away through a disappearing miniature, a changed turn list, HP, result text, Story or a screen reader. The witness can still be watching the dice after the roller sees the result. Neither blocks the other or an unrelated throw.

The inspector might show this while the renderer is still rolling:

```text
source          cue                progress
swing A         attack roll        settled
swing A         damage roll 1      playing
state B         fall               waiting for damage roll 1 / settled
```

If the miniature is already down, inspect the map's snapshot path. If the fall already shows as released, inspect its dependency and the report that satisfied it. The inspector describes playback, not proof of painted pixels.

## Separations that look like one thing

| Question | Source of truth |
|---|---|
| What belongs together? | Nonempty `Act.act`; even a reaction can share its trigger's tag. |
| What came next? | Delivered order, including order within a shared `Act.id` run. `run_end` closes that delivery unit, not the action. |
| Which swing appears in both response and stream? | `AttackAct.presentation_id` and existing response/stream matching. |
| Which throw just settled? | The live cue instance in this seat's playback, not the act tag or a replay of the same dice. |
| Can the player issue a command? | Current server authority, never the playhead. |

A root act can contain several reactions. If the delivered facts do not distinguish the relevant damage group, record the missing provider link rather than guessing from target or elapsed time. A missing outcome is not a miss.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| Shared markers (R2–R3) | A landing serves map and audio independently. | Renderers report actual progress. | Each effect estimates its own delay. |
| Explicit dependencies (R2) | One slow throw need not stop another. | The director names required ordering. | One queue for the whole table. |
| Retained progress (R3) | Late facts work without replay. | Playback must retain reachable markers even after diagnostic history rolls off. | Fire-and-forget notifications. |

## Edges

An unavailable renderer can bypass an effect and release delivered facts without claiming a painted landing. Interrupting a route does not synthesize future footsteps. On reconnect, rebuild from current truth and reject callbacks from the prior playback (R5). The inspector needs only bounded diagnostics, not a recording or a second scheduler (R4).

R6 leaves the snapshot integration open. The test is the first frame and announcement the player receives, not a change to an internal store. No Unreal implementation, editing controls or general replay system is required.

## Where a change lands

A footstep sound adds a consumer of a landing. A different die animation changes the renderer, not the release rule. A new kind of spell result changes the director's translation and its presentation, not the timeline's vocabulary.

## Source map

| Concern | Existing source |
|---|---|
| Delivery and identity | `rpg-api-protos/dnd5e/api/session/v1alpha2/act.proto`: `Act`, `WalkAct`, `Perception`, `AttackAct`, `StateChange` |
| Recipient boundaries | `rpg-toolkit/rulebooks/dnd5e/session/act.go`: `actsAfter`; `act_fold_internal_test.go`: `TestPerceptionStaysPerObserver` |
| Story order and walk completion | `rpg-dnd5e-web/src/components/session/combat-experience/useCombatStoryPacing.ts` and `session/useWalkPresentation.ts` |
| Map and snapshot paths | `rpg-dnd5e-web/src/components/session/`: `applyReveal.ts`, `downedReveal.ts`, `SessionEncounterView.tsx` |
| Live dice consumer | [Shared dice drawer #1907](https://github.com/KirkDiggler/rpg-project/issues/1907) |
