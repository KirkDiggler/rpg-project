# The interaction model

The Unreal client's own design: how hands become declarations against the
engine's two clocks, how the camera shows a round, and what the table sees.
Law for [design.md](design.md)'s open question O1; the walkthrough beside it,
[walkthrough.md](walkthrough.md), is the understanding. Rulings continue the
numbering of [design.md](design.md#rulings) from R12. The story is
[rpg-project#1237](https://github.com/KirkDiggler/rpg-project/issues/1237).

## Shape

```mermaid
flowchart LR
  subgraph hands["ARpgPlayerController — bindings, nothing else"]
    K["LMB cell / figure<br/>RMB-drag pan · MMB-drag orbit + tilt<br/>wheel: levels · WASD pan · Q/E rotate<br/>F · Esc"]
  end
  subgraph play["URpgPlay — intent → declaration"]
    I["ClickCell → Move(path)<br/>ClickFigure → Attack<br/>EndTurn(declaration)<br/>reads Afforded.clock"]
    S["status: whose turn · clock · afforded<br/>beats and refusals, the engine's words"]
  end
  subgraph wire["RpgWire — the engine's door"]
    A["Afford · Move · Attack · EndTurn<br/>GetView (the observer's knowledge)"]
    R["the record: beats"]
  end
  subgraph board["ARpgBoard — what is drawn"]
    F["figures: native or shape · shadows<br/>the ring · motion from the record"]
    C["the camera rig: levels, follow,<br/>follow-the-turn, the player's yaw"]
  end
  subgraph hud["ARpgHud — display only"]
    H["whose turn · clock · afforded buttons<br/>End Turn · standing · the record log (dev only)"]
  end
  K --> I --> A
  A --> S --> H
  R --> F
  I --> F
  S --> C
  F --> C
```

## Law

- The controller owns bindings and nothing else; every binding is one call
  into the play module, so no key knows what a verb costs.
- The play module owns intent and the declaration it becomes, and reads the
  clock the engine is on; it never draws, so a rule change cannot move a
  pixel.
- The board owns the figures, the floor, the shadows and the camera rig; the
  HUD owns display only and never calls the engine, so the table shows what
  happened and cannot make anything happen.
- Two streams reach the client: the **event stream**, the engine's account of
  what happened in words a player follows, and the **record**, the developer's
  evidence. The panel shows the event stream always and the record only in
  developer mode; they are tabs of one panel, never two panels.
- The panel is a bar along the bottom of the screen — the figure's sheet on the
  left, the verbs in the centre, the commit button on the right — with the
  event stream listed above it. Placement is the ruling; the skin is content.
- A left click on a known floor cell is `Move` along the path `Afford` gave;
  a left click on a seen figure is `Attack` on it. The panel's one commit
  button is `Wait` on the world clock and `End Turn` on the turn clock,
  offered only while the engine affords it — no key ends a turn (R17, R18).
- Q and E rotate the camera about the focus, one step of azimuth per press
  held; they move the camera and nothing else.
- The client draws what the player's observer has seen: a figure joins on
  `gained`, becomes a shadow on `lost`, returns on `gained`, and vanishes when
  its cell is re-seen empty; nothing is drawn the observer has never seen.
- A shadow is the figure as it was last seen — place and standing — grey and
  translucent, so the table remembers without knowing.
- The camera follows the player's figure by default. The wheel steps four
  levels; the transition eases and the pitch rides with the distance; the yaw
  is the player's and no level, follow or turn changes it.
- On another figure's turn the camera eases out one level toward the acting
  figure when it leaves the middle of the frame, and back with the turn; a
  manual step returns the level to the player until the turn changes.
- Motion comes only from the record; sound and animation are their own story.

## Rulings

| ID | ruling | status | scope | ruled by | date |
|----|--------|--------|-------|----------|------|
| R12 | The control scheme: left click walks or swings; right-drag pans; middle-drag orbits about the focus (azimuth, and tilt within −20° to −80°); the wheel steps zoom levels; WASD pans; F toggles follow; Escape leaves. (Its E binding for End Turn is superseded by R17.) The web's scheme is a reference, not law: a scheme is chosen because it makes sense. | settled — E binding superseded by R17 | unreal-client | KirkDiggler | 2026-11-28 |
| R13 | The HUD and control panel show whose turn and which clock; the verbs the engine affords, as buttons — a targeted verb arms a selection, an unafforded one is greyed with its reason; the standing of the figures and the ring on whoever acts; the beats and refusals in the engine's words as a developer-only log. No hit points: the session contract carries none. | settled | unreal-client | KirkDiggler | 2026-11-28 |
| R14 | The view is the player's knowledge: each player sees what their observer has seen and still sees, and nothing shared the engine did not share. A figure lost from sight stays as a shadow of what it was until it is seen again or its cell is re-seen empty. | settled | unreal-client | KirkDiggler | 2026-11-28 |
| R15 | The camera: follow the player's figure by default. Four levels on the wheel — A 760 cm / −35° / FOV 50, B 3,300 cm / −60° / 42, C 4,500 cm / −65° / 42, D 7,500 cm / −72° / 42 — eased over about half a second with the pitch riding the distance; B is the default. The yaw is the player's (north-up until orbited) and is never forced behind a figure. Follow-the-turn: from B, ease to C when the acting figure leaves the central 40 % of the frame, return to B with the turn. The over-the-shoulder view is a key held to look, not a mode. Numbers from the operator's own run on the camera spike. | settled | unreal-client | KirkDiggler | 2026-11-28 |
| R16 | Beats become motion as the game loop built it, from the record only. Sound and animation wait for their own story. | settled | unreal-client | KirkDiggler | 2026-11-28 |
| R17 | Q and E rotate the camera about the focus. End Turn is the HUD's button alone: a key that ends a turn is a key someone presses by accident. | settled | unreal-client | KirkDiggler | 2026-11-29 |
| R18 | The commit button is `Wait` in free roam and `End Turn` in a fight — the same slot, chosen by the clock the engine is on, as the contract itself describes `Wait`: the button a player outside a fight presses where End Turn sits in one. | settled | unreal-client | KirkDiggler | 2026-11-29 |
| R19 | Two streams: the event stream, the engine's account of what happened in words a player follows (speech, answers, checks, state), shown always; and the record, the developer's evidence, shown only in developer mode. Tabs of one panel, as the web has them. | settled | unreal-client | KirkDiggler | 2026-11-29 |
| R20 | The panel sits at the bottom of the screen — sheet left, verbs centre, the commit button right — with the event stream above it. Placement over polish: placeholders are right until the look is content. | settled | unreal-client | KirkDiggler | 2026-11-29 |

## Open

- **Camera and walls.** The rig does not avoid walls or occluders; an orbit
  low near the gatehouse can put a wall between the camera and the figure.
  Collision and occlusion handling are a later ruling, with the first frame
  that shows the need.
- **The join flow — settled by [lobby.md](lobby.md), rulings R21 and R22:**
  character select (with CREATE as a validated draft), lobby entry by join code,
  the party with the dungeon dropdown, the play seated by `encounter_id`.
- **Follow-the-turn's feel.** The dead zone (40 %) and the ease (half a
  second) are the spike's numbers; the HUD slice tunes them from frames and
  re-pins them here.
- **Hold or toggle.** The over-the-shoulder look is held on the spike; a
  toggle may suit play better once the HUD exists.
- **The seated member's own standing in free roam.** No contract surface
  carries it outside a fight (`Participant.standing` exists only on the turn
  clock), so the panel offers `Wait` unconditionally and shows the engine's
  refusal when it refuses. A surface for it belongs to rpg-api.
- **The event stream's source.** Which wire surface carries the engine's account for the client — the record's beats rendered as sentences, or a dedicated events surface — is settled by the first slice that shows it, from the contract as it stands.
- **Verbs without an interaction.** The engine affords Activate, Speak, Open
  and the rest; the panel shows a button only for a verb the client can
  execute, and each of those becomes a button when its targeting has a slice.
