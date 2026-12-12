# One door, sets of words: status

The law is [design.md](design.md); the walkthrough is [README.md](README.md).
The story is [rpg-project#1583](https://github.com/KirkDiggler/rpg-project/issues/1583).
The checked implementation plan, its gap dispositions and its task contracts
are in this file's history on the design PR
([rpg-project#1584](https://github.com/KirkDiggler/rpg-project/pull/1584)).

## Slices

| Slice | What | Merged | Tag |
|---|---|---|---|
| The world through one door | encounter: every world moment lands through one door, nothing changes | rpg-toolkit#2835 | encounter v0.325.1 |
| Opaque answer, row judge | mind/behavior: a row carries a sender's answer unread; the sender's row judge | rpg-toolkit#2834 | mind/behavior v0.33.0 |
| Senders own words | encounter: a sender owns its words; a list says its sender | rpg-toolkit#2836 | encounter v0.326.0 |
| Land | encounter: any sender lands a moment and gets its answer back | rpg-toolkit#2837 | encounter v0.327.0 |
| One view | encounter: one view of what he knows, for every door | rpg-toolkit#2841 | encounter v0.328.0 |
| Noted rows, machine side | mind/behavior: a row tests what he noted about the one a moment names | rpg-toolkit#2839 | mind/behavior v0.34.0 |
| Noted rows, encounter side | encounter: the same, read from his view | rpg-toolkit#2847 | encounter v0.330.0 |
| The table's words | tableplay: moments, notices, answers; a seat that cannot act sits out or folds | rpg-toolkit#2842, #2843, #2845 | rulebooks/dnd5e v0.282.0, v0.283.0, v0.283.1 |
| The side door leaves | encounter: `from:` lists; `play`, a state's list and `ways` refused by name; the site check knows a sender's naming moments | rpg-toolkit#2848, #2849, #2851 | encounter v0.329.0, v0.331.0, v0.331.1 |
| The table tells NPC seats | session: the table sender; the gambler; the caught cheater; the cheater at another table | rpg-toolkit#2850, #2852, #2854 | session v0.272.0, v0.273.0, v0.274.0 |
| Served and walked | protos, then rpg-api: a served moment names its sender and whether its step stands; sites and words served with the session's senders | rpg-api-protos#475; rpg-api#1366 | protos v0.1.309 |
| Cleanup: the generic modules | `State.Answers` and `Answer.Play` leave mind/*; the completion beat lands through the door; the encounter repinned and refusing retired words in stored data | rpg-toolkit#2856, #2857, #2858, #2861 | mind/machine v0.4.1, mind/behavior v0.34.1, encounter v0.331.3, v0.332.1 |
| Run view | web: landings, the whole list with the picked row marked, the Machine tab marking the state in force | rpg-dnd5e-web#1559 | — |
| Playtest | the operator plays the four story scenarios | — | — |

## Left to do

- The session pins encounter v0.332.1 (it is on v0.331.1), then cuts its tag.
- rpg-api pins that session tag.
- Playtest: [rpg-project#1598](https://github.com/KirkDiggler/rpg-project/issues/1598).
- A row names its cheat (R26): [rpg-project#1599](https://github.com/KirkDiggler/rpg-project/issues/1599), after its spelling is ruled (design Open 9).
- Gaps found while building:
  [rpg-toolkit#2855](https://github.com/KirkDiggler/rpg-toolkit/issues/2855),
  [rpg-toolkit#2853](https://github.com/KirkDiggler/rpg-toolkit/issues/2853),
  [rpg-toolkit#2859](https://github.com/KirkDiggler/rpg-toolkit/issues/2859),
  [rpg-dnd5e-web#1557](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1557),
  [rpg-dnd5e-web#1558](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1558),
  [rpg-project#1582](https://github.com/KirkDiggler/rpg-project/issues/1582).
