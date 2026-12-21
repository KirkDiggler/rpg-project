# What can one player reconstruct from Story?

[Brainstorming](brainstorming.md) · [Playback design](design.md) · [Snapshot boundary #1921](https://github.com/KirkDiggler/rpg-project/issues/1921)

This is a discovery worksheet, not a new wire contract. Read each row twice: **what should still be true after loading a checkpoint? What would I miss if I didn't watch it happen?** A narrated fact can remain in Story without becoming another field in the player's world model.

The inventory uses the [v1alpha2 Act envelope and bodies](https://github.com/KirkDiggler/rpg-api-protos/blob/aba36e4/dnd5e/api/session/v1alpha2/act.proto). The row labels are wire names, not proposed cue names. The last column calls out information the body alone doesn't establish. A refresh in [web's current invalidation policy](https://github.com/KirkDiggler/rpg-dnd5e-web/blob/7925ed22/src/components/session/actRefreshKeys.ts) is a clue, not proof that the field is missing.

## A checkpoint test before a coverage claim

In [eight controlled transitions](https://github.com/KirkDiggler/rpg-project/issues/1921#issuecomment-7884925514) the player’s live Acts matched `GetStory` after the previous complete run. Folding those Acts matched fresh reads for selected positions, known cells by region, placed IDs, door state, observed standing, active member, order and clock kind. The tests stopped other writes between the reads. They did not demonstrate an atomic checkpoint, arbitrary history reconstruction or a rendered frame.

| Gate in one player's view | Known floor | Visible now | What arrived |
|---|---:|---:|---|
| Closed initially | 2 | 2 | Initial knowledge |
| Open | 5 | 5 | Door state, three newly learned cells, sight change |
| Close | 5 | 2 | Door state and `knowledge_changed` |
| Reopen | 5 | 5 | Door state and `knowledge_changed` |

The last two transitions explain why **known floor and current sight need separate answers**. The renderer can keep all five hexes without knowing which three to dim. `VisibleCellsFor` computes the set at read time; the renderer must not run its own visibility rules. A ghost adds another question: what was the last observation this player actually held about the figure? Knowing a cell doesn't answer that either.

## Movement, discovery and interactions

| Act body | What this seat can retain | What it might experience | Limit or fresh read |
|---|---|---|---|
| `walk` | Delivered endpoint for self or a currently observed mover | Follow the path; share landings with discovery and sound | A repeated endpoint isn't a new step. A relayed route doesn't authorize drawing a hidden mover. |
| `relocate` | Only the disclosed endpoints | Departure or arrival, without footsteps | A missing destination isn't the origin. Reconcile current placement and visibility. |
| `barred` | Refused cell or door | Show the refusal and any linked answer, even without a walk | An attempted destination is not a position. |
| `stay` | No displacement | Wait or explain why nothing happened | No step or roll implied. |
| `door` | Supplied door state | Unlock check, key use, opening or closing | No resulting visible-cell set. |
| `perception` | See the separate perception rows below | Reveal, hear or remember | Respect the observer and `perceived.via`. |
| `sneak` | Recorded check; watcher only if supplied | Stealth dice | Not proof of who sees whom. |
| `interact` | The recorded prop interaction and supplied result | Check or authored feedback | Inventory, offers and resulting placement may need separate facts or reads. |
| `hold` | Named prop taken by a holder; source if supplied | Pick up or hand over | Not a complete inventory or permission to see a hidden giver. |
| `drop` | Prop released at the stated cell | Place it on the floor | Appearance and current sight remain separate. |
| `loot` | Who looted what | Search or collect | No list of transferred items. Check the sheet and view. |
| `equip` | Named slot, item and draw/stow change | Draw a sword | Not the entire loadout, appearance or updated offers. |

### Inside `perception`

| Detail | Lasting information | Playback opportunity | Limit |
|---|---|---|---|
| `cells` | Personal region/cell unions, scenery, placements, exits and structural patches | Reveal the batch at its landing | Not a new current-visibility mask. Preserve replacement semantics for openings. |
| `revealed` | Disclosed secret geometry and props | Reveal a secret | Don't infer nearby concealed content. |
| `sighted` | IDs gained, lost or changed; knowledge-change signal | Show a sighting or transition to memory | IDs don't supply a complete observation. Losing sight isn't proof the entity vanished. A later read may already describe a different moment. |
| `heard` | A sound at its supplied location, not a live sighting | Sound or directional notice | No identity or placement inferred from sound. |
| `discovery` | Check and roll | Discovery dice | A check alone doesn't disclose a secret. |

## Combat, health and status

| Act body | What this seat can retain | What it might experience | Limit or fresh read |
|---|---|---|---|
| `attack` | Strike outcome, damage and recorded dice | Roll, verdict, weapon impact, damage | Damage is not necessarily HP removed. A reaction can share the triggering move's tag. |
| `cast` | Spell, targets and supplied per-target results | Cast, saves, ward or miss | Don't invent damage, area lifetime or status changes from spell identity. |
| `save` | Supplied save result | Independent save roll | Consequences arrive separately. |
| `activate` | Typed results, including applied health amounts where provided, stabilization and condition facts | Ability use, saves, healing or a push | A result may be flat. Not every ability has a die or exposes all resource changes. |
| `death_save` | Delivered counters, recovery, stabilization, death and restored HP | Roll and reveal pips | Don't infer life state from zero HP or issue a continuation command. |
| `rest` | HP, restoration, hit dice and named resource refills | Rest and optional hit dice | Conditions and concentration can end in other entries sharing this ID. |
| `state` | See the six changes below | Reveal the supplied consequence | Never manufacture a change from a roll. |

### The health boundary

A disposable trace of the API's pinned toolkit modules showed where the two paths diverge. [Second Wind](https://github.com/KirkDiggler/rpg-api/blob/f7002f12/internal/integration/session/activation_acceptance_test.go#L341-L384) delivered requested 7, applied 2, before 8 and after 10. [Salve](https://github.com/KirkDiggler/rpg-api/blob/f7002f12/internal/integration/session/a_thing_gives_an_effect_acceptance_test.go#L281-L302) delivered 5 with no physical die. The character's [healing application](https://github.com/KirkDiggler/rpg-toolkit/blob/c2d6d266/rulebooks/dnd5e/character/character.go#L1890-L1942) distinguishes the roll from the actual restoration.

For two lieutenant blows the sheet went 12 → 5 → 0. [Damage application](https://github.com/KirkDiggler/rpg-toolkit/blob/c2d6d266/rulebooks/dnd5e/character/character.go#L1050-L1097) knew both endpoints. [Strike resolution](https://github.com/KirkDiggler/rpg-toolkit/blob/c2d6d266/rulebooks/dnd5e/resolution/strike.go#L790-L802) carried total damage into the outcome and [the session recorded that amount](https://github.com/KirkDiggler/rpg-toolkit/blob/c2d6d266/rulebooks/dnd5e/session/landings.go#L734-L759). Both attacks said 7. The second changed HP by only 5. A signed applied change could serve the fold without moving the cap into the client. It must reach only entitled seats: even an exact delta can disclose how many HP a creature had left.

### Inside `state`

| Change | What to retain or show | Limit |
|---|---|---|
| `DOWNED` | Named party fell; reveal at the relevant consequence | Not death, a complete life state or permission to occupy the cell. The skeleton's passage also changed in the fresh view. |
| `STANCE` | Stance between the supplied parties | Don't derive hostility rules or legal actions. |
| `CONCENTRATION_ENDED` | End the named spell's concentration | Don't remove unrelated effects by guesswork. |
| `CONDITION_REMOVED` | Remove the identified condition using supplied source information | Ambiguous instances require reconciliation. |
| `EXPERIENCE` | Individual grants and supplied totals | An early reward can spoil a defeat. |
| `MACHINE` | Supplied transition and reason | Not a client-side behavior machine or a new sighting. |

## Words, screens and game tables

| Act body | What this seat can retain | What it might experience | Limit or fresh read |
|---|---|---|---|
| `speech` | One perceived utterance, including only disclosed parts | Spoken words, a voice, or a visible speaker | Deduplicate by utterance. Missing speaker, words or addressee stay missing. |
| `show` | No world mutation | Private fade or words in authored order | Don't broadcast it or replay an old fade on reconnect. |
| `table_answer` | Who answered, sometimes without a pick result, temperament or roll | Authored activity or prop narration | A behavior die isn't automatically a combat throw. Speech carries a creature's words. |
| `table_step` | The supplied game-table state and disclosed result | Play the step, show dice or scores | A payment doesn't reconstruct the whole wallet or grant a stale move. |
| `speak`, `arrest` | Retired compatibility bodies | No new choreography | Don't build a second dialogue path around them. |

## Time, turns and decisions

The `clock` body covers more than time. A decision can interrupt playback without becoming an instruction to answer.

| Clock mark | What the seat can present | Limit or fresh read |
|---|---|---|
| `TICK` | World clock reading | Not the current fight round. A tick of 1 accompanied round 2 in the lieutenant run. |
| `TURN_ENDED` | Previous and next actor, when supplied | No general round or complete participant patch. |
| `FIGHT_FORMED` | Order, surprise, recorded initiative | Not full participant details. |
| `FIGHT_JOINED` | Joining member, roll if present, round and first eligible round | Don't calculate their order from a roll. |
| `FIGHT_DISSOLVED` | End the affected fight, with its cause | Not necessarily the end of the run. |
| `JOINED` | Member joined | Not self-placement. See [API #1331](https://github.com/KirkDiggler/rpg-api/issues/1331). |
| `EXITED` | Member departed, holding and exit as supplied | Check linked changes in the same delivery unit. |
| `ARRIVED` | Reserved placement, kind and cell | Not a complete current observation. |
| `SCENE_OPENED` | Scene boundary | Not a replacement for bootstrap knowledge. |
| `ENDED` | Ending and supplied outcome | Stop accepting obsolete commands immediately; don't spoil the pending scene. |
| `WINDOW_OPENED` | Announced step and offered reactions | Do not walk to `to` or infer a live choice from history. |
| `ROLL_WINDOW_OPENED` | Die and subtotal, identified offer and audience | Not the verdict. Only a current declaration can authorize a choice. |
| `WAKE_CUT` | Diagnostic counts | No reconstruction of dropped work. |

A refused entry keeps its place but provides no usable body. Unspecified enum values are not affirmative facts. `run_end` completes a delivery unit, not the player's experience of it.

## First playback experiment: one hex, two paths

The captured walk delivered `[2]`, a personal discovery of `(21,5)`, then `[2,3,4]`. The new hex was visible from a distance, not under the player's feet. The useful association was the discovery's place in the walk, not a match between coordinates.

A local test used the standalone timeline and web's `isOwnKnowledge`, `cellsPatchOf` and `applyCellsRevealed`. Starting with 143 known cells, the live projection held the early discovery until a manually reported landing. A late discovery applied after the same landing without a second footstep. Both produced the same 144 cell keys as a silent fold and a fresh read. The other-viewer and synthetic relay controls produced no personal patch.

This proves the known-cell fold in that example. It does **not** prove first painted frame, current visibility, ghost placement or safe handling of a newer full snapshot. The next useful test is to have the actual movement renderer report the landing and observe the first frame of the new hex.
