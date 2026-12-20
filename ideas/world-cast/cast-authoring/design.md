# Site cast authoring

## Shape

```mermaid
flowchart LR
  Library[Asset Library · Cast] --> Editor[Shared cast editor]
  Manage[Encounter · Cast] --> Editor
  Map[3D · selected person] --> Editor
  Editor --> Role[Site role and shared defaults]
  Editor --> Person[Individual choices]
  Role -->|inherit| Person
  Role --> Pool[Curated looks]
  Pool -->|choose or shuffle| Placement[Placed actor]
  Person --> Placement
  Placement --> Site[Authored site]
  Site --> Engine[Rules, conversations and behaviours]
  Site --> View[Appearance and motion]
  Intel[Landed intel] --> Engine
```

## Law

- **C1.** The site owns its cast. Regions organize furnishings, not membership. Asset Library, Cast and 3D edit the same people. A placement locates an actor; moving it does not change its role.
- **C2.** A role groups people and supplies shared defaults. Role, individual identity, placement, rules reference, faction and appearance are distinct. Several roles can share rules. A merchant’s look grants neither merchant rules nor merchant behaviour.
- **C3.** A role supports repeated placement and individually authored members. An author can name and customize one placed person without changing siblings. Shared edits reach inheritors; an individual choice overrides only its own setting. The authored site preserves the distinction on reopen.
- **C4.** A role’s look collection contains author-selected published looks across bodies, not every possible variant. An author can choose directly or shuffle without repeating until the collection is exhausted. The resolved look persists, not a request to reroll on load. Reshuffling changes only targeted appearances. [World Cast R3–R5](../design.md) govern compatibility and motion.
- **C5.** A person can carry shared conversations and individual lines. A local edit does not rewrite the shared conversation. Display names do not identify speakers or select rules.
- **C6.** A person can inherit multiple behaviours and carry individual additions. Assigning leadership to one guard does not change other guards or sever unrelated inheritance. The engine owns responses to landed intel, action selection and each actor’s progress. An animation is not an action.

## Rulings

| ID | status | scope | ruled by | date |
|---|---|---|---|---|
| C1 | settled | Site-wide cast and shared authoring surfaces | KirkDiggler | 2026-12-19 |
| C2 | settled | Role independent of rules, looks and actions | KirkDiggler | 2026-12-19 |
| C3 | settled | Reusable defaults and individual exceptions | KirkDiggler | 2026-12-19 |
| C4 | settled | Curated looks, individual choice and shuffle | KirkDiggler | 2026-12-19 |
| C5 | settled | Shared and individual speech | KirkDiggler | 2026-12-19 |
| C6 | settled | Composable behaviours and individual leadership | KirkDiggler | 2026-12-19 |

## Open

- **Identity lifecycle:** How does a placed extra become a reusable named member? What remains when their last placement is removed? Can the same unique person occupy two placements?
- **Shuffle scope:** How does an author protect a deliberate selection, and how does the editor handle incompatible explicit activities during a shuffle without silently dropping them?
- **Inheritance:** How do role defaults, faction defaults, individual suppression and priority edits resolve into one ordered behaviour list? What happens when a shared entry with a local exception is removed?
- **Persistence:** Which authoring records retain role identity and overrides alongside resolved site data? How do imports without those records stay editable without guessing roles from rules references?
