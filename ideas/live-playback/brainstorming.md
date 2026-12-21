# Live playback — brainstorming

[Walkthrough](README.md) · [Agreed design](design.md) · [Playback director #1378](https://github.com/KirkDiggler/rpg-project/issues/1378)

Working notes from the December 19–20, 2026 discussion. The examples below are experiments, not a second spec. In particular, the tracks, cue names, and presentation references are ideas we're trying out.

## The picture that made it click

A skeleton falls. Then the damage dice explain why. Meanwhile, around a blind corner, a room lights up before the fighter has taken a step. What do those two problems have in common?

**The client has received more of the story than the player has experienced.** That's useful. We want the server to keep going and the director to be able to write ahead. We just don't want a fresh snapshot to give away the next moment.

Kirk's picture was a live buffer: the director writes a timeline as events arrive, and things play as the renderer crosses points on it. Think of a movie being written just ahead of the viewer. Sometimes the next scene already exists. Sometimes the player hasn't made the decision that determines it yet.

```mermaid
flowchart LR
    A[One player's ordered Acts] --> D[Director]
    D -->|Writes presentation cues| T[Timeline and playhead]
    T -->|Ready work| R[Renderers]
    R -->|Reached markers| T
    T -->|Read-only view| I[Inspector]
```

The video editor analogy helps with overlapping tracks. It breaks down at the ruler across the top. We don't know how many milliseconds a roll takes. We know that **this roll settling** matters. Different viewers can reach that point at different times.

The [Unreal corner walk](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1506) gave us a feeling worth preserving: discover the room as you enter it. It didn't choose our implementation.

## Keep the director easy to explain

Kirk asked, “so the director is the translator of the events right?” Yes. Introducing a box called *translators* made it sound as though events had to go through another system. Movement, attacks and speech can just be different parts of the director.

- The **engine** says what happened and what this player knows. The player's input goes back through current engine offers, never through the playhead.
- The **director** translates those facts into what the player experiences together, before or after something else.
- The **timeline** knows how to wait for points on other cues. It doesn't know what an attack is.
- A **renderer** knows how to perform a cue and report progress. It doesn't need to know who is waiting.
- The **inspector** reads the same output. It doesn't consume ready work or decide when to release it.

The question to ask when adding a footstep sound: can it share the landing that reveals the floor without changing the floor renderer? And when floor knowledge arrives late, can the floor appear without making the sound play again?

## Start with the language the renderer needs

One `AttackAct` can already carry dice, outcome and damage. Handing the whole thing to an attack renderer would ask it to direct the scene. At the other extreme, instructions for spawning, rotating and slowing individual dice would make rendering decisions upstream.

The useful middle is **roll these dice**, **show this verdict**, **show this damage**. A roll doesn't need the target's remaining HP. A verdict doesn't need a physics simulation. The director can change their timing without changing how dice look.

| Instruction we're exploring | What the renderer needs | What another cue might wait for |
|---|---|---|
| Walk | Member, delivered path, movement kind, continuation when applicable | A particular landing; route completed |
| Roll | Roller, original faces and sides, kept/discarded dice, ordered rerolls and their reasons | The group settled, including its rerolls |
| Add dice | Which roll to extend, new dice, contributor and reason | Those additional dice settled |
| Show verdict | Participants and supplied outcome | Verdict shown |
| Show damage | Affected member and supplied amount | Damage shown |

A useful test for the boundary: **does something outside this renderer need to coordinate with this moment?** If so, expose a marker. If new information arrives later, another cue may be needed. Otherwise let the renderer manage its own details. A marker doesn't have to mean the end of the animation.

We'd like the vocabulary to say which markers each cue supports, so a walk can report a numbered landing but not a dice settlement. That typing belongs above the generic timeline. The table isn't a TypeScript API, and it doesn't settle whether a renderer uses meshes, icons, text or audio.

### Two dice that look similar but behave differently

**Great Weapon Fighting.** The original pool is `[1, 5]`. The first die rerolls from 1 to 6. The existing tray can take the recorded history in one instruction and animate the hop on the resting die. In the [renderer probe](https://github.com/KirkDiggler/rpg-project/issues/1378#issuecomment-7883651543) its last hop ended on the final generated frame. No other component needed to schedule the hop. The flat Strength modifier didn't need a throw at all.

**Bardic Inspiration.** The fighter rolls 15, sees a subtotal of 20 and has a choice. The original window doesn't contain the eventual bonus die. It supplies a face and total, but no full dice terms. The existing d20 path can present it; the full-pool reader alone cannot.

```text
Fighter's d20 settles → subtotal 20 → current choice, if still available
                                      │
                       keep the die   ├──→ supplied total 20 → verdict
                       spend the die  └──→ add Bella's d6 → settles → supplied total 26 → verdict
```

The final attack contains **both** the original d20 and the contributed d6. Sending that entire pool to the tray as a new roll would throw the d20 twice. The bard contributed the die; it's still the fighter's roll.

There's no need to freeze the entire timeline while waiting. The next part hasn't been written yet. The bard can still be watching the d20 when the answer arrives. A prompt is different from a recorded effect: it needs both the right playback moment and a live offer for this player. Never resurrect an answered choice just because playback caught up.

## What stays the same when the presentation continues?

The most promising distinction from the identity experiment:

| Question | Example | What the answer is for |
|---|---|---|
| What caused this? | The attack's `Act.act` tag | Relate facts across the story. |
| What are we updating? | The fighter's existing attack roll | Let the renderer add a die without starting over. |
| Which instruction just finished? | The bonus-die cue | Release precisely its dependents. |

One attack can produce an attack roll and a separate damage roll. One attack roll can take two cues. And one move can contain somebody else's attack. Those are three reasons not to collapse the identities into one ID.

In a local probe, the paused response, window and final swing resolved to one attack-roll reference within the seat. Two cue handles updated the same displayed group from `[15]` to `[15, 6]`. Repeating the first settlement didn't release the verdict. A witness and a fresh playback scope had their own references even with the same wire token.

A shared reference is a candidate **only where continuity matters**. A one-shot sound may need none. A track answers a different question: whose previous work should this wait for? Two rolls in the same person's lane aren't necessarily the same roll.

Movement already has a related distinction. `moveController` can append cells to an in-flight journey or start a fresh route if the figure has stopped. Both get a new sequence number. Speech's `utterance` identifies versions of one spoken line; it doesn't establish a continuing conversation. We don't yet have a reason to invent a universal presentation registry.

## What the encounters taught us about tracks

A track in these experiments was just a way for the director to remember a relevant marker under a key. The timeline never needed a track type. Different parts of the director could take prerequisites, write cues, and return a marker for whoever came next.

### The guard answers twice

The fighter walks into a guard, then tries the door he guards. Grouping by act alone let the second reply start before the fighter arrived. Waiting for the first reply to finish before attempting the door fixed the order but coupled movement to speech duration.

A narrower alternative worked too: let the fighter try the door while the guard speaks, but don't let the guard talk over himself. The attempts need their own order. Delaying the first refusal showed that speech order alone couldn't prevent both refusals appearing together. A guard who never answers shouldn't stall the next attempt. [Guard recording and first trial](https://github.com/KirkDiggler/rpg-project/issues/1378#issuecomment-7882615731)

### The lieutenant swings twice

Walk → Action Surge → two longsword attacks. Both swings had the same attacker, target, dice, damage and empty presentation IDs. They were separate occurrences. Only the second attack's tag carried the player's fall and party defeat. Fight dissolution used the initiating **end-turn** tag instead.

The actor's progress connected movement, activation and attacks across tags. The causal links connected each swing to its own consequences. Passing the turn marker to the named next actor stopped the walk from overtaking the handoff. [Lieutenant experiment](https://github.com/KirkDiggler/rpg-project/issues/1378#issuecomment-7883001921)

### The fighter interrupts a skeleton's walk

Here the relationship runs the other way. The actor changes, but the move tag stays the same. The skeleton reaches 4. The engine asks about leaving 4 for 5. **The question isn't a footstep.**

```text
Walk [4] → opportunity attack window
           ├── hold                 → continuation [4, 5, 6]
           ├── miss                 → continuation [4, 5, 6]
           ├── hit, 11 damage       → continuation [4, 5, 6]
           └── critical, 19 damage  → downed at 4; no continuation
```

The reaction waited for the fighter's prior activity and the interrupted move. Its result became a prerequisite for the continuation. We didn't have to cancel a predicted route. [Opportunity attack experiment](https://github.com/KirkDiggler/rpg-project/issues/1378#issuecomment-7883149005)

The first segment's `[4]` really was a landing. The continuation's first `4` was the repeated endpoint. Dropping the first cell unconditionally loses a step; announcing every array entry invents one. The movement helper already distinguishes these cases. The hook sees individual leg completion, but the session currently receives route completion.

## What the inspector could tell us

Imagine the skeleton is already on the floor and the drawer is still playing:

```text
Source       Cue                  Progress
swing A      attack dice          settled
swing A      damage dice          playing · reroll 1 → 6
state B      fall                 waiting for damage shown
```

If the fall is still waiting, look for a snapshot or rendering path that bypassed the hold. If it already released, look at the dependency and which report satisfied it. That's the value of preserving cue origins and reasons. An inspector can't prove what pixels were painted.

## Whose world are we playing back?

Kirk put it this way: “I see hexes you have not yet because I moved into the next room.” Even at the same point in the encounter, the two of us can have different maps. If I last saw a skeleton at the door, my map can remember it there while yours shows it across the room. Neither of us should learn its hidden position by replaying the other's history.

**Fold what this player learned. Play what they experienced while learning it.** A footstep sound and a discovery can use the same landing. Only the discovery belongs in the restored map. A remembered figure keeps the observation this seat last had, not a live figure with a translucent material. A friend telling me something doesn't by itself make it my own observation.

```text
                         one player's released moment
                        /                             \
      lasting change to their projection      one-time experience
      remember the newly learned floor        hear the footstep
      apply the HP change                     see the roll settle
      keep the last observed position         hear the door shut
```

One event can contribute to both columns. A renderer chooses whether health appears as a bar, a number or something else. The director doesn't issue an instruction to update a health bar. Conversely, a roll can settle without changing HP at all.

### The number to show and the change to apply

We first asked for resulting HP on every attack. Kirk's event-sourcing example was simpler: start with Alice at 24 HP, fold the damage and healing she received, and read the result from the projection. The question is whether we know the **applied** change, not whether we got another copy of the sheet.

| Moment | Result the player can see | Change to their HP projection, if entitled |
|---|---|---|
| Second Wind at 8 of 10 | Rolled 7 | +2 |
| Salve at 31 of 40 | Restored 5 without a die | +5 |
| Longsword against 5 HP | Dealt 7 | −5 |

These are observations from the integration harness, not three proposed event types. Healing and damage could share one signed-change vocabulary. The sheet owns both limits. The fold doesn't reapply resistances, clamp a roll, infer a fall or disclose private HP to a witness. A witness might get the blow and a separate fall but no private change at all. [What survives onto the wire](act-inventory.md#the-health-boundary).

### Where does the bookmark go?

Kirk's shorthand: “keep cursor, fold less than and replay greater than”. With the existing exclusive `after_id` read, a checkpoint **through C** includes C. Restore it, silently fold `C < id ≤ P` through the player's last fully presented run P, then play the later live work. Historical replay is a separate mode; reconnect must not throw old dice again.

Received is not presented. If the walk is done, an attack is halfway through its dice, and an independent roll has finished, the last safe contiguous cursor is still the walk. One ID alone can't represent a partial attack or the later completed roll. Keep their live progress distinct from the durable bookmark. Whether to preserve such partial progress across a restart is a separate question.

This also puts a limit on the idea of a checkpoint: a newer snapshot cannot reconstruct what I knew *before* it. The snapshot needs a matching Story boundary, and the suffix needs to carry the changes we intend to fold. [#1921](https://github.com/KirkDiggler/rpg-project/issues/1921) tracks the first problem; the [Act inventory](act-inventory.md) examines the second.

## Where to pick this back up

1. **Who holds presented state?** R6 stays open. Follow one early atlas and one lethal snapshot to the first visible frame and announcement. A disappearing turn list, XP award or fight ending can spoil a roll just as easily as the miniature falling. [Lethal swing](https://github.com/KirkDiggler/rpg-project/issues/1378#issuecomment-7882936341)
2. **What does the drawer update in place?** Try one attack roll receiving a bonus die in both compact and expanded views. The existing result selector can expose 26 before the d6 settles. Check what the player actually sees. [Bardic Inspiration](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1632#issuecomment-7883047868)
3. **What counts as a landing or settlement?** Connect reports to the correct instance. Distinguish a painted marker from reduced motion, interruption, unavailable presentation and catch-up. A missed marker can't strand dependents or pretend an unwalked step happened.
4. **When can we forget a reference?** Late facts need reached markers. A new seat, replay or unrelated roll must not inherit them. Diagnostic history and live dependency retention need not have the same lifetime.

The [standalone timeline](https://github.com/KirkDiggler/rpg-dnd5e-web/pull/1634) supported these local experiments without changes. The probes used captured or harness-generated recipient Acts, manually driven markers and selected renderer helpers. They did **not** demonstrate a live drawer, per-hex painting, or all the ways a game screen can reveal a result. Those are the tests that count for [combat](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1632) and [exploration](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1506).
