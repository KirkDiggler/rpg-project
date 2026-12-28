# Finding a piece and furnishing a region

Working shape for [asset discovery #1815](https://github.com/KirkDiggler/rpg-project/issues/1815). The [existing contract](design.md) still owns identity, appearance, evidence and delivery.

## What the author can do

Find a nightstand without knowing the pack’s name for it. Compare substitutes, find pieces to go with one bed, or furnish an empty region without selecting any prop. Recommendations offer exact looks; the author still chooses what to place.

```mermaid
flowchart TD
  A[Asset: type, uses, dimensions] --> V[Shared discovery vocabulary]
  L[Look: visible color, materials, finish] --> V
  V --> C[Eligible looks in Studio]
  Q[Search and explicit filters] --> C
  C --> R[Rank for the chosen question]
  S[Selected look] --> M[Looks similar or Similar use]
  S --> W[Goes well with]
  P[Chosen reference looks] --> W
  I[Author's explicit region intent] --> G[Goes well in]
  B[Region palette] --> G
  D[Placed pieces] --> G
  M & W & G --> R
  R --> H[One card per prop with matching finish and reason]
```

## Three ways to describe a room

A name-only shortcut is cheap but cannot tell whether *The Watch* is a guardroom or a tavern. A required room template is consistent but forces a captain’s bedroom and office into a single category. **Proposed: optional structured intent.** Start with one or more purposes and optional style. Test occupant, wealth and condition on real rooms before making them standard fields. Blank means unspecified. Renaming a region does not change its purpose.

Intent says what the author wants. The palette records looks under consideration. Placements record what is there. A lamp in the palette is not a lamp already in the room. A prop can serve multiple purposes; an alternate use is not a claim about collision, support or gameplay. Matching a room is a suggestion, not a placement restriction.

## The first comparison

| Author action | Useful result | Failure to catch |
|---|---|---|
| Search `nightstand`, `night stand` or `bedside table` | Direct matches first, then suitable side tables and small drawers with reasons | A synonym promotes every table or dresser indiscriminately |
| Looks similar to a bunk bed | Similar shape and finish, including other beds | The chosen finish makes no difference |
| Similar use to the same bed | Other complete sleeping options, including visually different ones | An insert ranks as a standalone bed |
| Goes well with the bed | A compatible footlocker, lamp or small table, independent of region | More beds dominate the results |
| Goes well in an empty barracks | Bunks, storage and equipment without an active asset | Nothing appears until a prop is selected |
| Change intent to bedroom + private office | A writing desk, reading light and bedside storage gain relevance | The room name or a stale selected prop overrides intent |

Use these same scenes and selections for a before/after comparison. Check relevance with the author, not just counts. Keep exact refs, compatible finishes, human corrections, literal fallback and private inventory boundaries. No inferred room labels, auto-placement, training collection or deployment in this cut.

## Finish line

The design deliverable is an agreed shape, a contract and walkthrough with a checked implementation plan on #1815. The implementation proof is a local Studio comparison on the current catalog with coverage, result reasons and latency, save/reopen of explicit intent, and a repeat ingestion that only enriches changed inputs. Record operator judgments on [#1816](https://github.com/KirkDiggler/rpg-project/issues/1816) before proposing rollout.
