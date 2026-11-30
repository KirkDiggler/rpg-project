# Walkthrough — the interaction model

The understanding of [interaction.md](interaction.md), the Unreal client's
design for hands, camera and table ([rpg-project#1237](https://github.com/KirkDiggler/rpg-project/issues/1237)).
It cites rulings by ID; the law lives there, not here.

## What this is

Four components divide one question — *what happens when the player does
something* — so that no part can answer it alone. The controller turns input
into calls; the play module turns calls into declarations the engine already
defines and reads back the engine's words; the board draws what the player's
observer knows and keeps the camera; the HUD shows the play module's status
and offers the verbs the engine affords. It reuses the game loop's admission
by sight (R14), the record's motion (R16) and the content mount (R6, R10,
R11), and introduces no second visibility rule, no client-side rules and no
camera collision.

## Component shape

```mermaid
flowchart LR
  PC["ARpgPlayerController<br/>(RpgBoard)"] -->|ClickCell · ClickFigure · EndTurn · Level · Orbit| P["URpgPlay<br/>(RpgBoard)"]
  P -->|Afford · Move · Attack · EndTurn · GetView| W["rpgwire::Session<br/>(RpgWire)"]
  W -->|Afforded · record beats · sightings| P
  P -->|PlaceFigure · SetFigureSide · Shadow · Focus| B["ARpgBoard<br/>(RpgBoard)"]
  B --> C["the camera rig<br/>(RpgBoard)"]
  P -->|status: turn · clock · afforded · log| H["ARpgHud<br/>(RpgBoard)"]
  W -.->|the roster and view carry the refs| B
```

## Ownership and contracts

| Component | Owns | Input → output |
|---|---|---|
| `ARpgPlayerController` | bindings | a key or pointer event → one call on `URpgPlay` (`ClickCell`, `ClickFigure`, `SetLevel`, `Rotate`, `Orbit`, `Pan`, `ToggleFollow`); End Turn has no binding — the HUD's button calls `URpgPlay::EndTurn` (R17) |
| `URpgPlay` | intent and the clock | `ClickCell(Cell)` → `Session::Move(path)` with the path `Afford` gave; `ClickFigure(Member)` → `Session::Attack`; the commit button → `Session::Wait` on the world clock or `Session::EndTurn(declaration_id)` on the turn clock (R18); every call first reads `Afforded.clock` and `Afforded`'s rows |
| `rpgwire::Session` (`RpgWire`) | the engine's door | the gRPC verbs; back come `Afforded`, the record's beats, the sightings (`Session::View`) and the roster (`Member` with `kind`, `class_ref`, `monster_ref`, `appearance_ref`) |
| `ARpgBoard` | what is drawn | `PlaceFigure(member, side, cell)`, `SetFigureSide`, `SetFigureDowned`, `Shadow(member)`, `ClearShadow(member)`; the camera rig's focus and level |
| the camera rig (in `ARpgBoard`) | where the camera is | the focus figure's position, the level (A–D), the player's yaw and pitch, the acting figure → the camera's transform each tick |
| `ARpgHud` | display | `URpgPlay`'s status → text and buttons; a button press → one call on `URpgPlay` |

**Refusals.** The controller does not know what a verb costs or whether it is
afforded. The play module does not draw and does not decide who is seen — the
engine's sightings decide. The board does not call the engine and does not
compute rules from meshes. The camera rig does not choose the focus on its
own: the play module names it (the player's figure, or the acting figure under
R15). The HUD does not call the engine and does not keep state the play module
does not have.

## Walk one thing through

A click on a floor cell at level B while it is Alice's turn on the turn clock.

The controller deprojects the pointer to a ray (`DeprojectMousePositionToWorld`)
and asks the board which known cell it hits (`ClickCell(FIntPoint)`); it adds
nothing else. The play module asks the engine what Alice is afforded
(`Session::Afford`), takes the `Move` declaration and the path the engine
would allow, and sends `Session::Move(session, alice, path, declaration_id)`.
The engine answers with a record of beats; the play module hands each beat to
the board's motion (`RpgMotion`) and each refusal, with its reason, to the
status. The board moves Alice's actor along the beat's cells — the native
figure if her reference resolved, the shape if not (R10) — and the camera rig,
following her, keeps her at the focus while the yaw stays where the player
left it (R15). The HUD redraws the status line: still her turn, the clock, the
verbs now afforded. What survives the whole trip is Alice's identity and the
cell; what is derived at each hop is the path (engine), the motion (board)
and the text (HUD).

The wheel: one step is `SetLevel(B→A)`; the rig interpolates distance and
pitch over about half a second, keeps the yaw, and keeps following — the
player sees the camera come down toward the shoulder and the figure grow.

## Separations that look like one thing

| Query | Source of truth |
|---|---|
| whose turn it is | `Afforded` and the turn beats — never the HUD's last button |
| who is seen | `Session::View`'s sightings — never what the board has drawn |
| where the camera looks | the play module's focus and the player's yaw — never the figure's facing |
| what the table remembers | the board's shadows — never a figure the engine still lists |
| what happened | the record's beats — never the client's intent |

An implementation that merges *who is seen* with *what is drawn* draws a
figure the engine has lost. One that merges *where the camera looks* with
*the figure's facing* swings the camera behind the figure every time she
turns — the thing R15 forbids. One that merges *what happened* with *the
client's intent* shows a move that was refused as if it had been made.

## Trade-offs

| Decision | Benefit | Cost / boundary | Not taken |
|---|---|---|---|
| bindings only in the controller (R12) | a scheme change touches one file | the play module's API must name every gesture | a controller that decides |
| End Turn on the button alone (R17) | a turn cannot be given away by a slip of the finger | ending a turn takes a click | an End Turn key |
| the yaw is the player's (R15) | the figure can be looked at from any side; turning never moves the camera | the player can lose the figure behind a wall — Open | a follow that swings behind the figure |
| four fixed levels with the pitch riding the distance (R15) | every player sees the same framings; the transition is a thing to see | no continuous zoom about the cursor | a continuous band |
| follow-the-turn with a dead zone (R15) | a round is watchable without a lurch | the camera moves on someone else's turn | a fixed camera; BG3's unconditional follow |
| shadows from the board (R14) | the table remembers what it saw without a second knowledge model | a shadow can be stale until the cell is re-seen | clearing figures on `lost`; client-side line of sight |
| the record log dev-only (R13) | the table sees the game, not the plumbing | a developer flag to remember in Development builds | the log at the table |

## Edges

- No camera collision or occlusion handling (Open).
- No hit points anywhere: the session contract carries none (R13).
- Shadows keep the last *seen* standing; a figure that fell out of sight stays
  standing in the table's memory until seen again.
- Sound and animation are not modelled here (R16); motion is the record's.
- The join flow is not modelled here (Open).

## Where a change lands

- *A fifth zoom level, or a different default:* the level table in the camera
  rig; R15 re-pinned. No other component.
- *A new verb on the HUD (open a door):* `URpgPlay` gains the intent method and
  the `Session` call; the HUD gains the button from `Afforded`'s list; the
  controller gains nothing unless a key is wanted.
- *The camera must not go through walls:* the camera rig alone — a trace from
  the focus outward that shortens the arm; the play module and HUD are not
  touched.
- *Shadows should also fade with time:* the board's shadow actor; the
  sightings' semantics do not change.

## Source map

| Concern | Where |
|---|---|
| bindings | `Plugins/RpgWire/Source/RpgBoard/Private/RpgPlayerController.cpp` |
| intent, the clock, status | `Plugins/RpgWire/Source/RpgBoard/Public/RpgPlay.h`, `Private/RpgPlay.cpp` |
| the engine's door | `Plugins/RpgWire/Source/RpgWire/Public/RpgSession.h` (`Afford`, `Move`, `Attack`, `EndTurn`, `View`) |
| figures, shadows, the rig | `Plugins/RpgWire/Source/RpgBoard/Public/RpgBoard.h`, `Private/RpgBoard.cpp` |
| motion | `Plugins/RpgWire/Source/RpgClient/Public/RpgMotion.h` |
| the HUD | `Plugins/RpgWire/Source/RpgBoard/Private/RpgHud.cpp` |
| the look and the levels' constants | `Plugins/RpgWire/Source/RpgBoard/Public/RpgLook.h` |
| the scenarios that gate it | `scripts/play.sh`, `scripts/lookcheck.py` |

## The lobby

The join flow is [lobby.md](lobby.md)'s (R21, R22); its pieces sit beside the
interaction model's. `URpgLobby` (in `RpgBoard`) owns the three screens' state
and calls `rpgwire` for `CharacterService` (list, the draft's create, updates,
validate, finalize) and `LobbyService` (create, join, set ready, start, stream,
leave, list dungeons); `ARpgHud` draws each screen from a model the same way it
draws the panel; `URpgPlay` is created only when `StartEncounter` answers, with
the `encounter_id` as its session. The refusals: the lobby module never draws,
the HUD never calls the engine, and the play module never learns where its
session came from.
