# Site cast authoring

## Shape

```mermaid
flowchart LR
  Library[Asset Library · Cast] --> Editor[Shared cast editor]
  Manage[Encounter · Cast] --> Editor
  Map[3D · selected person] --> Editor
  Editor --> Role[Site role]
  Editor --> Person[Cast member]
  Role -. groups .-> Person
  Definitions[Reusable behaviours] -->|explicit ordered assignments| Person
  Role --> Pool[Curated looks]
  Parts[Published body, parts and colors] -->|compatible choices| Editor
  Pool -->|choose or shuffle a configured look| Placement[Placed actor]
  Pool -->|default idle| Idle[Presentation choices]
  Person -->|individual override| Idle
  Idle --> Placement
  Person --> Placement
  Placement --> Site[Authored site]
  Site --> Engine[Rules, conversations and behaviours]
  Site --> View[Appearance and motion]
  Intel[Landed intel] --> Engine
```

## Law

- **C1.** The site owns its cast. Regions organize furnishings, not membership. Asset Library, Cast and 3D edit the same people. A placement locates an actor; moving it does not change its role.
- **C2.** A role organizes people and their look collection. Joining or changing a role does not assign rules, conversations, equipment or behaviours. Role, individual identity, placement, rules reference, faction and appearance are distinct. Several roles can share rules. A merchant’s look grants neither merchant rules nor merchant behaviour.
- **C7.** A role supports repeated placement and individually authored members. An author can name and customize one placed person without changing siblings. The site preserves explicit assignments on reopen. A creation preset, if offered, fills in choices once and creates no parent link.
- **C4.** A role’s look collection contains author-selected published looks across bodies, not every possible variant. An author can choose directly or shuffle without repeating until the collection is exhausted. The resolved look persists, not a request to reroll on load. Shuffle draws looks only. It never draws people, assigns behaviours, changes their priority or rerolls a person’s identity. [World Cast R3–R5](../design.md) govern compatibility and motion.
- **C5.** A person can carry shared conversations and individual lines. A local edit does not rewrite the shared conversation. Display names do not identify speakers or select rules.
- **C8.** Each person’s explicit behaviour list references reusable definitions in priority order. Editing a shared definition changes what its users run; assigning, removing or reordering a reference changes only that person’s list. Leadership belongs only to the guards given that assignment. The engine owns responses to landed intel, action selection and each actor’s progress. An animation is not an action.

- **C9.** A look collection can specify a default idle. A saved look can specify its own idle, and an individual placement can override it. The most specific choice wins: placement, saved look, collection, then natural appearance idle. Shuffle draws a configured look, not a separate random animation. An unsupported explicit idle is reported, not silently replaced. Presentation choices never assign a behaviour or trigger a game action.

- **C10.** Changing a collection idle affects future placements. Updating existing placements is an explicit author choice with a count and one undo. Only compatible people placed from that collection using its default qualify. Saved-look choices, individual choices and placements with no known source are protected. A person can return to the collection default without linking behaviour.

- **C11.** The Cast Library composes a look as character creation does. Hair and facial hair are independent choices, including no hair and no beard where supported. A shared hair color applies to hair and beard without recoloring skin or clothing. The selected NPC body determines available parts, never the actor’s rules or player race. One exact published appearance reference resolves the complete visual choice, including when downed. Existing appearances keep their original appearance and identity.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| C1 | settled | Site-wide cast and shared authoring surfaces | KirkDiggler | 2026-12-19 |
| C2 | settled | Role independent of rules, looks and actions | KirkDiggler | 2026-12-19 |
| C3 | superseded | Role defaults and individual exceptions → C7 | KirkDiggler | 2026-12-19 |
| C4 | settled | Curated looks, individual choice and shuffle | KirkDiggler | 2026-12-19 |
| C5 | settled | Shared and individual speech | KirkDiggler | 2026-12-19 |
| C6 | superseded | Inherited behaviours and individual additions → C8 | KirkDiggler | 2026-12-19 |
| C7 | settled | Independent members, no cast-role inheritance | KirkDiggler | 2026-12-19 |
| C8 | settled | Explicit ordered assignments to shared definitions | KirkDiggler | 2026-12-19 |
| C9 | settled | Collection idle, saved look and individual presentation override | KirkDiggler | 2026-12-19 |
| C10 | settled | Opt-in bulk update for eligible collection idles | KirkDiggler | 2026-12-19 |
| C11 | settled | Character-creation-style composition of supported NPC looks | KirkDiggler | 2026-12-19 |

## Open

- **Identity lifecycle:** How does a placed extra become a reusable named member? What remains when their last placement is removed? Can the same unique person occupy two placements?
- **Shuffle scope:** How does an author protect a deliberate selection, and how does the editor handle incompatible explicit activities during a shuffle without silently dropping them?
- **Existing sites:** How does an author turn a faction-supplied list into explicit assignments while seeing which behaviour owns a post?
- **Persistence:** Which authoring records retain role identity and explicit choices alongside resolved site data? How do imports without those records stay editable without guessing roles from rules references?
