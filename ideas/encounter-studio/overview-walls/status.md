# Overview walls · current status

**State:** active

**Goal:** From the 3D overview, draw two joined walls, fit a static window and an attached door, and ship the verified slice to web `dev`.

**Now:** The castle reproduced a camera jump on inspector resize. Web `da2a984e` fixes that path and all 47 viewport tests pass. The preview is playable, not merge-ready; joined height and six failures from the prior full gate are still open. No web PR yet.

**Camera check:** On the populated castle, six wheel inputs zoomed the orbit distance from 222.55 to 163.59. Opening Wall and selecting a body preserved it. Narrowing the canvas from 752 to 639 px by dragging the inspector sent the distance to 257.19. The fit effect treated an aspect change as a new workspace. A regression test failed before the fix and passed after. The earlier workshop-floor trace found no reset on either wall commit.

**Next:** Inspect the managed-preview camera check on web da2a984e; confirm the dock really resized without changing zoom or orbit target.

**Then:** Check joined-height preview against the committed wall. Triage the six failures, preserving free-draw coverage for users who uncheck the aids; rerun the gate before review.

**Needed:** none

**Where:** Both repos use `feat/overview-walls`. [Slice and acceptance plan](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531) · [Studio design](../design.md) · [browser evidence at `b9f9d282`](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7388066417). Operator preview: `localhost:3048`.

Update this snapshot in place when the state or next owner changes. The branch history carries earlier snapshots.
