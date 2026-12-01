# The player UI: from an offered action to a remembered outcome

A player at the castle gate should be able to point at the captain and answer three questions: **What can I do here? Why would I choose it? What actually happened?** The first two are about a decision still in the player's hands. The third is about a fact the engine has already established. The UI needs to connect them without presenting a possibility as a result.

This is the overview for the [player-contract story](https://github.com/KirkDiggler/rpg-project/issues/1351). It sits above the [client design](design.md), [interaction model](interaction.md) and [seat/lobby design](lobby.md). It describes responsibilities, not a prescribed screen layout or a delivery queue.

## One encounter, two paths through the UI

```mermaid
flowchart LR
  S[Engine: facts disclosed to this seat] -->|atlas, current sightings, roster| B[Board and memory]
  S -->|declarations, candidates, effects| O[Current action offer]
  B -->|point at figure| F[Local action and target focus]
  O -->|choose action or focus a row| F
  F --> R[Board highlight]
  O --> P[Action information]
  F --> P
  F -->|explicit choice| C[Commit current verb and references]
  C --> E[Engine resolves or refuses]
  E -->|disclosed outcome| H[Player history]
  E -->|walk steps or roll result| T[Presentation: landing or die settle]
  T -->|release related facts| H
  T -->|release related visual change| B
  H --> U[Recent cues and full reader]
```

**Looking is local.** Moving the pointer between two guards changes which offer the player is reading. It does not swing, walk closer, speak, roll dice, or reserve the target. **Resolving is authoritative.** The engine can refuse a choice even after the last preview said it was available.

## The parts a player needs

| Player question | UI responsibility | Shape it reads; what it must not guess |
|---|---|---|
| Where am I, and whose turn is it? | Seat, board and turn indicator | The selected character and active lobby identify the run. `GetWhere`, `GetAtlas`, `GetView`, `GetRoster` and the clock/turn describe different facts. A roster name is not a position. Known floor is not current sight. A last-seen figure is a memory, not a target. |
| What can I do? | Action bar | `Afford` returns declarations for this actor, including distinct attack variants, selectors, availability and reasons. Show the offered weapon or action, not a locally compiled list of verbs. Keep a withheld offer distinct from an omitted one. |
| Who or what do I mean? | Shared targeting | Board and list both write one local focus. Match a creature by member ID, not its printed name. Say projects offered lines by member; Attack projects candidates of the **chosen declaration**. A spell with a point, area or several recipients needs its own selection semantics, not a pretend creature ID. |
| What changes if I choose this target? | Action information | Ordered base facts come from `Declaration.information`. Actor `effects` carry applicability, reason, benefit and participation. A candidate's `effects` replace answers on matching actor rows by opaque ID; its `held_effects` belong to the target and stay separate. Recompute the **display** from the original offer on each focus, not from the last guard's preview. |
| What sends the choice? | Action-specific commit | Picking a speaker opens their lines; only an eligible current member/option/revision sends `Speak`. Clicking an available attack candidate sends the selected weapon declaration and target. A pending line can be read but not sent. Esc backs out of the local choice. Withdrawal, loss of sight or a changed selector invalidates stale input. |
| What happened, and can I find it later? | Roll, board feedback and history | The actual swing/roll, disclosed story acts, and observed standing are different evidence. Show related history when the die settles; release newly observed personal floor on its matching landing. Data arriving later shows on receipt, without replaying the action. Recent cues and the full reader point into one history; the raw record is not player narration. |

The UI need not put all of that on screen at once. Keep **the decision** readable near play: action, target, availability or refusal, and the effect that matters. Let the player expand the breakdown without losing focus. Font, row size, wrapping and click area need to work together on a small window and a large display. A compact HUD and a larger inspector can present the same answer; configuring how much to show must not change what is true. Neither client needs the other's widget tree.

The [inspection system sketch](inspection.md) follows one offer through transient hover, full details and invalidation. It separates this read path from playback timing.

## Walk the castle gate

1. **Arm the dagger.** Its base damage, grip and reach belong to the offer. They stay put when focus moves. The global action gate answers whether the rogue can act; the candidate gate answers whether this declaration can reach this guard. An out-of-reach guard can still be inspected. Neither gate is an effect modifier.
2. **Point at the Guard Captain.** Ring and panel use the same focused member. Sneak Attack may say *Depends — needs advantage or another enemy of the target within 5 feet*. Show that, even if Hopkins looks adjacent. Proximity does not prove hostility. Against a target for which the engine answers *Applies · +1d6 damage*, the same panel shows that answer without recognizing the name “Sneak Attack.” The extra die is a possible benefit, not damage dealt.
3. **Inspect, then commit.** Dueling's *+2 damage* and Bless's *+1d4 to the attack roll* affect different parts of an action. Display the supplied benefit and reason; do not add them together. A later choice is not an automatic contribution. A disclosed source of advantage is not a prediction of the final roll after disadvantage or other influences. If the target is still available, clicking it commits the attack. Hovering away commits nothing.
4. **Read what happened.** The player sees the real roll settle and can recover the verdict and disclosed damage in history. A floating **4** would be another rendering of *four damage dealt to this target by this act*, not the preview's `+1d6`, a subtraction of two HP snapshots, or evidence that the captain fell. A fall requires its own disclosed fact. The engine owns audience; presentation timing cannot make a private fact safe to disclose.

The Commoner exercises the same design without a weapon: focus the person, select an offered line, then recover the words, actual check and reply from history after its compact cue expires. The gatehouse walk exercises it without a target menu: a step landing, personal floor disclosure, and a guard's current sighting need not arrive together. A later sighting cannot place the guard retroactively.

## Where a change belongs

| If we want… | Change here | Boundary |
|---|---|---|
| A new effect in an existing preview | The rule supplies another `EffectRow`; web and Unreal render the same fields. | No `if Bless` or `if Raging` in either HUD. A sheet condition alone does not establish applicability. |
| To highlight **who makes Sneak Attack possible** | The engine must first disclose an optional reference to that participant as evidence for this answer. The board could then highlight an already-visible figure. | The current target answer has state, reason and benefit, not a witness. The effect source is not a witness. Do not parse English, inspect hidden actors, or draw a line to a remembered position. |
| An area spell preview | The action supplies the selector kind and disclosed footprint. The client draws the preview and gathers exactly the required input. | A footprint is not a list of creatures the spell will hit. No client range or line-of-sight rules. |
| A damage marker or footstep sound | Add a presentation consumer of the disclosed act or actual landing. Share the act/target identity with the reader where supplied. | Do not send a second verb, wait on a widget timer, or pause the entire encounter. A general playback director is a separate design question. |
| Larger text or a less busy panel | Change the Unreal presentation. Keep focus and the projected answer intact when the panel resizes or switches between compact and detailed. | A layout change needs no engine deployment. A missing gameplay fact needs an engine contract, not a cleverer widget. |

## Find the seam in code

- **Rules and wire:** [per-target Sneak Attack examples](https://github.com/KirkDiggler/rpg-toolkit/blob/a097088a/rulebooks/dnd5e/session/effects_test.go), [declarations, candidate answers and action information](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha1/types.proto), [story acts and roll evidence](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha2/act.proto).
- **Web reference:** [`actionTooltip.ts`](https://github.com/KirkDiggler/rpg-dnd5e-web/blob/96f317a5/src/components/session/combat-experience/actionTooltip.ts) projects base and contextual answers; [`ActionInformationContent`](https://github.com/KirkDiggler/rpg-dnd5e-web/blob/96f317a5/src/components/session/combat-experience/ActionInformationContent.tsx) renders them. The reusable part is the distinction between those jobs.
- **Unreal:** `rpgwire::ReadDeclaration` keeps the offer; `Declaration::Focus` selects its answers. `URpgPlay` owns local focus and commit; `ARpgBoard` and `ARpgHud` consume it. `AtLanding` and `FinishRoll` mark actual presentation progress. See the [client source for the targeting example](https://github.com/KirkDiggler/rpg-dnd5e-unreal/tree/d7e7513/Plugins/RpgWire/Source) and the [player checklist](https://github.com/KirkDiggler/rpg-project/issues/1352) for play evidence.
