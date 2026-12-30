# One dwarf, two bodies

[Design](design.md) · [Story](https://github.com/KirkDiggler/rpg-project/issues/1971)

| Owner | Contract |
|---|---|
| Private provider | Matches each race and class to geometry, sockets, outfit targets and body-aware defaults. |
| Character creation | Changes only `body_ref` when switching; submits the entire appearance on every edit. |
| Toolkit | Stores bounded opaque identity, without enforcing a list of models. Projects public customization only. |
| API and protocol | Carry the reference without interpreting it. |
| Web | Uses trusted entries for previews, portraits, live play and recovery. An unknown reference is not a URL. |

Start a dwarf with no explicit facial hair. Select Female: the default is clean-shaven, and no slot is written. Return to Male: the dwarf default beard returns. Pick Beard 02 explicitly and change body again: it stays. Change the outfit and reopen the draft: the chosen body and beard remain. A teammate sees that same player fall and recover without a new choice or a different body.
