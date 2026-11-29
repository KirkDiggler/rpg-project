# 2026-11-29 — When does a walked hex reveal the room?

[Unreal player contract story](https://github.com/KirkDiggler/rpg-project/issues/1351)

## Question

A player asks to walk a long route around a blind corner. The server decides which steps happen, where the walk pauses or stops, and which observations this seat receives under the encounter's sharing policy. Can the client reveal each new patch as the figure reaches the step that exposed it, without guessing visibility? The operator reports seeing hexes early on web; this entry does not diagnose that run.

## Evidence

- At the Unreal pin `v0.1.296`, [`session.v1alpha1.MoveResponse`](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha1/service.proto#L222) distinguishes actual steps, paused/stopped/completed movement, and movement that continues on the stream. Its `discovered` field summarizes changes to observer contacts across the walk; it is not a per-step map patch.
- The existing [`session.v1alpha2` act stream](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha2/act.proto) has ordered walk segments and a separate `Perception.cells` body for newly learned layout. Its `observer` and `perceived.via` distinguish personal knowledge from a friend's observation shown to the viewer. A shared observation alone is not permission to add cells to the viewer's own map.
- The toolkit's [`TestPerceptionStaysPerObserver`](https://github.com/KirkDiggler/rpg-toolkit/blob/a097088a553cb9262ffc688d7fd3cbfb8da8e87f/rulebooks/dnd5e/session/act_fold_internal_test.go#L296) puts a **figure sighting** between two steps. It expects walk → sighting → walk for Alice and one uninterrupted walk for Bob, who never received the sighting. This is a source reading, not a live test of hex discovery.

- In the [Unreal gatehouse playtest](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/15#issuecomment-7262410180), Kirk saw only gatehouse floor in his line of sight and no guards until he rounded the corner. During the walk from (−5,15) toward (−7,14), the client logged three `cells_revealed` beats for `move:01M8MH25GY0QEY7FR3HZRPDGMY`, a floor rebuild from 139 to 154 known cells, and both gate guards being spawned after their sighting notifications. Restart returned the seat to 128 known cells. These are known-cell counts, not visible-cell counts, and the log does not pair a specific new floor cell’s first rendered frame with a footstep.

## Interpretation

A reveal need not carry a new step-index field if the recipient's stream already places it between the right walk segments. Conversely, a fresh atlas can contain the right hexes and still be the wrong source for this animation frame. Receiving a fact and showing it are distinct. The client owns playback pace, not an acknowledgement that makes the server proceed.

## Next

Trace one long free-roam walk around a corner that reveals cells and then stops early. Compare the requested route, the actual movement and perception stream for that seat, and the frame on each side of the corner. Before the revealing step, the new cells must remain hidden; at that step, the delivered cells appear, without waiting for the whole walk to end. No motion or reveal may be attributed to an unwalked step. Repeat with another seat and sharing on/off; judge each seat only against its own delivered facts. If stream ordering suffices, record a playback finding. If not, keep the smallest ambiguous trace as an alpha2 design note. No new wire field is proposed.
