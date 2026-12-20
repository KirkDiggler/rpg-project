# From a cast role to a person at the table

[World Cast #1871](https://github.com/KirkDiggler/rpg-project/issues/1871) · [Design](design.md) · [Brainstorm](brainstorm.md) · [Visual library](../README.md)

The author builds people from published looks, rules, lines and reusable behaviours. The proposed Cast editor brings those choices together. It does not replace the rules engine or make the private Motion Lab a dependency of Studio.

## Component shape

```mermaid
flowchart TB
  subgraph Web Studio
    Library[Asset Library] --> Edit[Cast editor]
    Cast[StudioCast] --> Edit
    Inspector[StudioArrangePanel] --> Edit
    Edit --> Defaults[Site roles and member choices]
    Defaults --> Palette[StudioCreaturePalette]
    Palette -->|place| Site[RoomDraftDocument]
    Defaults -->|resolve shared and individual edits| Site
    Site -->|select actor| Inspector
  end
  subgraph Toolkit
    Site --> Compile[dungeonspec]
    Compile --> Composer[behaviour composer]
    Compile --> Speech[conversation carriers]
    Compile -->|read-back| Edit
  end
```

## Ownership and contracts

| Owner | Input → output | Boundary |
|---|---|---|
| Studio Cast editor | Role defaults, curated looks and individual edits → authored choices | A role needs identity independent of the rulebook `ref`. The current `CastMember` groups by that ref; adding more recipes to `scene.creaturePalette` alone does not create distinct roles. |
| Published appearance catalog | `GeneratedNpcAppearance` and supported choices → exact `appearanceRef` | A family is a source of looks, not the author’s collection. Missing explicit choices need a visible explanation, not a replacement body. |
| Studio placement | A specific member or role selection plus a map cell → actor declaration and bindings | The actor ID survives a rename or costume change. The selection must not rewrite another actor’s defaults. |
| Conversations | Shared `conversations` lines, carrier `use` and personal lines → speech available to a speaker | The engine identifies carriers. Editing one greeting must not fork or overwrite an entire shared conversation. |
| Behaviour authoring | Shared definitions and individual choices → ordered `behaviors` bindings with actor-local attachment IDs | A row bundle is not a machine attachment. The editor must distinguish a missing list from an explicit empty list. |
| Toolkit compiler and composer | Bindings, recipe inputs, actor state and events → independent machine progress and action selection | Reject duplicate local attachment IDs and ambiguous physical state authority. Studio must not rerun the decision to explain it. |

## Walk one thing through

At the keep’s [Lady’s Favor table](../../keep-dungeon/design.md#mess-hall-and-ladys-favor), choose a noble, guard and merchant. Leave seats for players. Pick the merchant’s look from the site collection. A choice such as `dnd5e:npcs:village:male-01-style-03-b` becomes the placement’s `appearanceRef`, not the key for the person. Give this merchant a name, an individual greeting and assassin rules. A second merchant keeps the shared greeting and ordinary rules. Reopening the site must recover which choices are personal, not just two flattened copies (C2–C5).

Give the guard a leadership behaviour as well as ordinary duty. A later edit to duty still reaches that guard. In the QA castle, use the posted gate guard as the harder check: adding leadership must not transfer control of the doorway from the post routine. Where state-bound permissions need a source, `behaviorState` names one attachment. Another guard can run the same duty definition with independent progress (C6).

When relevant intel lands, the composer previews the machines. On an action opportunity the first requesting attachment in priority order gets the selection. Data-only transitions can commit alongside it. If its table has no eligible row, the next machine does not get a second draw. Adding leadership therefore needs an intentional position, not merely another checkbox.

## Separations that look like one thing

| Question | Authority |
|---|---|
| Who belongs in the Merchant list? | The author’s role assignment, not `monsterRef`, costume or room. |
| What can a role draw next? | Its curated collection. A saved actor already has a concrete look. |
| Which behaviours run? | Materialized attachment list, with independent state per actor. |
| Which rows can a machine reuse? | Bundles expanded with `use` and `with` inside its decision tables. |
| What does a guard know? | Intel that reaches that actor, not the author’s omniscient view. |

## Approaches and trade-offs

| Approach | Benefit | Cost |
|---|---|---|
| Keep grouping by rules and shuffle one body’s palettes | Little editor work | Authors cannot distinguish two Commoner-based roles or curate across bodies. |
| Copy a complete character on placement | Simple runtime input | Later changes cannot distinguish inherited values from deliberate personal choices. |
| Preserve role links and exceptions, resolve for play (proposed) | Shared changes remain useful and the engine receives concrete actors | Studio must preserve provenance, report conflicts and show the effective order. The storage contract remains open. |

## Edges and changes

`behaviors` omitted inherits the faction’s whole list; an explicit list replaces it, and `[]` clears it. Appending only leadership to an otherwise inherited guard would lose duty. Role inheritance is an authoring problem, not a change to that runtime rule. A saved run retains its own materialized configuration and progress; editing the source site is not live mutation of that run.

New looks belong to the provider and catalog. New role collections and the scope of shuffle belong to Studio. New decision semantics belong to the toolkit. The open questions in [the design](design.md#open) separate those changes from a storage or migration commitment.

## Source map

| Concern | Source |
|---|---|
| Role grouping, default family, shuffle | `rpg-dnd5e-web/src/concepts/world-building/cast.ts` — `defaultLookFamily`, `shuffleCastLooks` |
| Authoring surfaces | `rpg-dnd5e-web/src/concepts/encounter-studio/` — `StudioCast`, `StudioCreaturePalette`, `StudioArrangePanel`, `NpcLookPicker` |
| Shared speech and machine editing | Same directory — `StudioSharedLines`, `StudioInteractions`, `StudioBehaviours`, `MachineStateEdit` |
| Binding, replacement, body authority | `rpg-toolkit/rulebooks/dnd5e/encounter/dungeonspec/` — `behaviors.md`, `behaviors.go`, `bundles.go` |
| Selection and progress | `rpg-toolkit/mind/behavior/composer.go` — `Composer.Decide`, `Composer.Observe` |
