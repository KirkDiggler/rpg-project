# Inspect a decision without making it

Design sketch for [Unreal inspection](https://github.com/KirkDiggler/rpg-project/issues/1393), one part of the [player UI](player-ui.md). Start with the web team's [action-information design](../action-information/design.md), especially R6–R9: inspection is inert, scoped to a current offer, and readable without fighting the pointer. Our second swing is not a better tooltip class. It is a way for a client engineer to add a new source of information or a new place to read it without teaching either one about the other.

```mermaid
flowchart LR
  Board[Point at a figure] --> Focus[Inspect a subject]
  List[Focus an action or target row] --> Focus
  Offer[Current seat offer] --> Project[Project the subject's information]
  Focus --> Project
  Project --> Card[Compact tooltip]
  Project --> Details[Full inspection]
  Focus --> Ring[Focused figure]
  Commit[Explicit player intent] --> Engine[Resolve or refuse]
  Engine --> Release[Release disclosed outcome at its cue]
  Release --> History[History entry]
  History --> Inspect[Inspect the resolved act]
```

## A small contract to build against

These names describe proposed client values, not protobuf messages or services to deploy.

| Value | What it means | Lifetime |
|---|---|---|
| **Inspection subject** | A question with identity. For an action: *this seat, this declaration selector, optionally this candidate member*. For a resolved outcome: *this seat and this released act*, not the weapon currently equipped. | Hover/focus replaces the transient subject. Opening details pins its identity, not a copy of live facts. Leaving the seat clears both. |
| **Inspection content** | A read-only answer with a heading and ordered sections. For an action: description and base facts; candidate availability and reason; your effects with candidate answers applied; target-held effects kept separate. An effect retains state, participation, benefit and reason as fields until rendering. | Project from the current offer on focus or offer change. If a candidate or selector is withdrawn, clear the ring and say the offer is no longer current in pinned details. Do not silently switch to the next guard. |
| **Inspection surface** | The compact view shows the decision and what changes it; full details show descriptions, sources and reasons where supplied. Both read the same content. A board decoration can consume a disclosed member reference; it never consumes a sentence. | Hover, Tab, scroll, pin and close are local. Reading the panel must not click the board behind it. Pinning information never reserves a target or authorizes a stale action. |

**What the second client changes.** Web already separates `buildActionTooltip` and `ActionInformationContent`. Unreal's focused wire projection likewise preserves the facts, but `DescribeAttackPreview` flattens them into one `FString` for the HUD. That is a reasonable last step for one card, not the interface for the next consumer. Keep sections typed until each surface chooses its amount of detail. Do not build a registry of every possible game object up front: add a subject when there is a second real question to answer, not because a widget supports hovering.

## Walk one subject through

Arm **Dagger** and point at the captain. The board supplies a member ID; keyboard focus on his row supplies the same ID. Resolve it against the selected declaration's current candidates. Start with the dagger's ordered facts. Replace the matching actor effect's state, reason and benefit by ID; a blank replacement benefit clears the old one. Append the captain's held effects separately. The card can read **Sneak Attack · Depends** with the provider's reason. Full inspection can explain what Sneak Attack does without claiming it will trigger. Moving to another guard uses the original offer again, never the captain's modified rows.

Now suppose the provider says **Applies · +1d6**. That suffices for a tooltip. It does *not* suffice to point at Hopkins as the reason: the current target answer doesn't identify a witness. [The engine request](https://github.com/KirkDiggler/rpg-project/issues/1392) asks whether it can safely do so. If it can, the full reader could offer “show participant” using that reference. If it cannot, both readers still work. Missing evidence does not turn *Applies* into *Depends*.

## Where the director fits — and where it does not

Inspection answers **what can I know about this decision now?** A target change needs no animation cue and must not wait for an unrelated roll or patrol. The [playback director idea](https://github.com/KirkDiggler/rpg-project/issues/1378) answers **when can this already-disclosed outcome be shown?** It does not assemble tooltips, compute rules or grant disclosure. The two paths meet at a released fact: a marker can point to the same act that the history reader explains. Neither the marker nor the reader should manufacture damage by parsing the other's text. Until release, inspecting history must not bypass the die settle. Late facts need no invented wait.

**A useful design check:** add a new provider-authored effect and both inspection surfaces can show it without a feature-name branch. Add a compact layout and no rule or wire field changes. Add an identity the engine never disclosed and neither a tooltip nor the director can supply it. These are separate changes with different owners.
