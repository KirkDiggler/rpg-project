# The lobby

How a player gets into a session: the Unreal client's join flow, in the web's
shape. Law for [design.md](design.md)'s "seated by command-line switches" stopgap
and [interaction.md](interaction.md)'s open item *the join flow*; rulings
continue the numbering from R21. The story is
[rpg-project#1237](https://github.com/KirkDiggler/rpg-project/issues/1237).

## Shape

```mermaid
flowchart TD
  S1["CHARACTER SELECT<br/>my characters · CREATE · PLAY"] -->|PLAY: character_id| S2["LOBBY ENTRY<br/>CREATE LOBBY · paste a join code · JOIN"]
  S2 -->|CreateLobby / JoinLobby| S3["PARTY<br/>join code + Copy · members · ready · host<br/>Dungeon dropdown · READY UP · START (host)"]
  S3 -->|StartEncounter(dungeon) → encounter_id| P["the play<br/>seated in that session"]
  C["CREATE<br/>a draft: what ValidateDraft requires,<br/>in the engine's order"] -->|FinalizeDraft| S1
```

## Law

- A player enters through the lobby, never through switches: character select,
  lobby entry, the party, the play. The command-line switches seat scenarios and
  developers only.
- The lobby is a room joined by a reference: the host creates it and the code is
  shown with a way to copy it; there is no list of sessions to browse.
- A lobby needs a character. The character comes from the character service:
  the player's existing ones to play, or a new one created as a draft — the form
  asks what the engine's validation requires, in the engine's order, and
  nothing more.
- The party shows the engine's own words for the room: each member's character
  name, host, ready and connected, live from the lobby stream; the dungeon is
  chosen from the dungeons the engine lists for the player.
- `StartEncounter`'s `encounter_id` is the session the play is seated in — the
  same seat the switches hand it today.
- The three screens are placeholders until the look is content; their placement
  and order are the ruling.

## Rulings

| ID | ruling | status | scope | ruled by | date |
|----|--------|--------|-------|----------|------|
| R21 | The lobby is a join-code path: the host creates the room and others join by its code; the code is shown with a way to copy it; the dungeons load into a dropdown; there is no list of sessions. | settled | unreal-client | KirkDiggler | 2026-11-29 |
| R22 | Three screens in the web's order — character select, lobby entry, the party — placeholders for now. The minimum is create a character, select a dungeon, play: CREATE is in the character screen, as a draft validated by the engine. | settled | unreal-client | KirkDiggler | 2026-11-29 |

## Open

- **The character screen's rest** — VIEW SHEET, DELETE, the appearance and
  ability-score choices of the web's fuller creation — waits for a character
  slice; the draft form asks only what validation requires.
- **Auth.** The lobby and character calls carry the development scheme's player
  id; a signed-in player is R4's hosting question, not this design's.
- **Two players in one scenario.** The scripted gate drives the host alone
  (one member ready is all ready); the two-player room is the operator's turn.
