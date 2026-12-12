# 2026-11-29 — When does a walked hex reveal the room?

[Unreal player contract story](https://github.com/KirkDiggler/rpg-project/issues/1351)

## Question

A player asks to walk a long route around a blind corner. The server decides which steps happen, where the walk pauses or stops, and which observations this seat receives under the encounter's sharing policy. Can the client reveal each new patch as the figure reaches the step that exposed it, without guessing visibility? The operator reports seeing hexes early on web; this entry does not diagnose that run.

## Evidence

- At the Unreal pin `v0.1.296`, [`session.v1alpha1.MoveResponse`](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha1/service.proto#L222) distinguishes actual steps, paused/stopped/completed movement, and movement that continues on the stream. Its `discovered` field summarizes changes to observer contacts across the walk; it is not a per-step map patch.
- The existing [`session.v1alpha2` act stream](https://github.com/KirkDiggler/rpg-api-protos/blob/v0.1.296/dnd5e/api/session/v1alpha2/act.proto) has ordered walk segments and a separate `Perception.cells` body for newly learned layout. Its `observer` and `perceived.via` distinguish personal knowledge from a friend's observation shown to the viewer. A shared observation alone is not permission to add cells to the viewer's own map.
- The toolkit's [`TestPerceptionStaysPerObserver`](https://github.com/KirkDiggler/rpg-toolkit/blob/a097088a553cb9262ffc688d7fd3cbfb8da8e87f/rulebooks/dnd5e/session/act_fold_internal_test.go#L296) puts a **figure sighting** between two steps. It expects walk → sighting → walk for Alice and one uninterrupted walk for Bob, who never received the sighting. This is a source reading, not a live test of hex discovery.

- In the [Unreal gatehouse playtest](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/15#issuecomment-7262410180), Kirk reported seeing only gatehouse floor in his line of sight. The initial note said the guards appeared when he rounded the corner; that timing was incorrect (see correction below). During the walk from (−5,15) toward (−7,14), the client logged three `cells_revealed` beats for `move:01M8MH25GY0QEY7FR3HZRPDGMY`, a floor rebuild from 139 to 154 known cells, and both gate guards being spawned after their sighting notifications. Restart returned the seat to 128 known cells. These are known-cell counts, not visible-cell counts, and the log does not pair a specific new floor cell’s first rendered frame with a footstep.

**Correction, later in the playtest:** Kirk clarified that the guards appeared **as movement began**, not when the figure reached the corner. The log timed a sighting against incoming records, not against the animation. The first step was enqueued at `20:48:35.447`; both guard figures were created by `.714`. One animated step takes `0.40 s` in this build.

The [seat’s story replay](https://github.com/KirkDiggler/rpg-project/issues/1351#issuecomment-7262568192) distinguishes three boundaries for that move. The segment ending at (−6,15) precedes five newly learned gatehouse hexes. After (−6,14) come five more and sight of the captain and `gate-1`. After (−7,14) come five more and `gate-2`. All are this observer’s own perceptions. Other actors’ events interleave; the link is the move’s act tag and the ordered segments, not adjacency or elapsed milliseconds.

## Interpretation

A reveal need not carry a new step-index field if the recipient's stream already places it between the right walk segments. Conversely, a fresh atlas can contain the right hexes and still be the wrong source for this animation frame. Receiving a fact and showing it are distinct. The client owns playback pace, not an acknowledgement that makes the server proceed.

## A named hex, frame by frame

[Two disposable-seat captures](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/18#issuecomment-7262744014) paired floor hex (−4,10) with its third landing. In ordinary playback the floor pixel changed on frame 832; the first footstep landed on 837 and the revealing step on 849. Both guards were drawn on 833, though the seat learned of the first on step two and the second on step three. Holding only the animation until deliveries were in made the distinction visible at rest: floor on 819, guards on 820, first landing on 835. The history also admitted guard activity before sight; this was an expanded-reader entry, not an observed foreground cue.

The floor payload is sufficient for this walk. Placement is different: the sighting names `gate-2` without a cell. The seat’s current view immediately after the walk placed the guard at (−2,8); two waits later the same seat’s current view put it at (−4,10). Both reads were correct when made. The second cannot stand in for where the guard was first seen.

## Floor playback, before the second look

[Unreal PR #22](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/22) keeps the joining atlas but stops using later atlas snapshots to paint floor. Both saved castle walks confirm that the observation and the animated steps use the same ordering keys, even though their streams can arrive in either order. In the board regression, a full atlas and all three discoveries arrive before the figure moves: the three landings each add only their five cells, including (−4,10) on the third. The two new tests failed before the change and passed after it. That establishes a client projection loss and a usable contract for floor; it measures the board’s state, not the first rendered pixel.

## Next

Rerun the same pixel check against the changed floor playback. Resolve how a replay gets guard placement as of sight before promising the same for figures; do not fill that gap from the developer record. Then trace one long free-roam walk around a corner that reveals cells and stops early. Compare the requested route, the actual movement and perception stream for that seat, and the frame on each side of the corner. Before the revealing step, the new cells must remain hidden; at that step, the delivered cells appear, without waiting for the whole walk to end. No motion or reveal may be attributed to an unwalked step. Repeat with another seat and sharing on/off; judge each seat only against its own delivered facts. If stream ordering suffices, record a playback finding. If not, keep the smallest ambiguous trace as an alpha2 design note. No new wire field is proposed.
