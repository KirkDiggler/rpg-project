# Where does the patrol ghost stand?

2026-11-29 · [Gatehouse playback, Unreal #18](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/18)

## Question

When a guard takes a lap out of sight, does the board remember the guard where the player last saw them? The distinguishing case is seeing the old spot empty without finding the guard at the new one.

## Evidence

In the [builder’s castle walk](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/18#issuecomment-7262909422), the player at (−8,17) saw the guard at (−4,10). From one step back neither that hex nor the far patrol post was visible. The seat still remembered the guard standing at (−4,10), including after a wait. But Unreal drew the grey ghost at the far post, (−2,8), instead. The guard’s patrol steps had arrived before the loss; the board froze the figure at the end of those steps.

Stepping forward made the old spot visible again, but not the guard. The seat then held the identity with no position. The ghost disappeared without a new sighting of that guard, three rendered frames before the player landed. On a separate pass, seeing the guard elsewhere replaced the ghost with one live figure. Neither capture is an operator playtest.

## Interpretation

The server distinguished *I saw them there*, *I remember them there*, and *I know who they are but no longer know where*. The renderer used the latest patrol position in place of the second fact. Waiting to draw that same position would only give the wrong answer later. This extends the [floor reveal finding](2026-11-29-when-does-a-walk-reveal-the-room.md): a presentation needs both the right fact for this observer and the right time to show it.

## After the fix

In the [repeat walk](https://github.com/KirkDiggler/rpg-dnd5e-unreal/issues/18#issuecomment-7263904120), the guard stayed solid at (−4,10) through frame 825. On the loss landing, frame 826, it turned grey there. A wait did not move it. It stayed grey through frame 924 of the step back; on landing, frame 925, the old post showed bare floor. The unseen post showed floor in all thirteen samples. [Unreal PR #20](https://github.com/KirkDiggler/rpg-dnd5e-unreal/pull/20) keeps the between-delivery tick and a third unrelated footstep in the regression so neither a network callback nor the end of the whole walk can stand in for the landing. This was a builder walk of the patrol case. It does not settle the floor reveal or what appears in history.
