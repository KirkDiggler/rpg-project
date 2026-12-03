# Overview walls · current status

**Goal:** From the 3D overview, draw two joined walls, fit a static window and an attached door, and ship the verified slice to web `dev`.

**Now:** Drawing works in the operator’s hands. The operator reports having to zoom back in twice and wants new walls to match the surrounding height. The preview is playable, not merge-ready: the latest full gate built successfully but had six failing tests (12,050 passed) on wall defaults and editing. No PR yet.

**Camera check:** In an isolated Chromium session on the small workshop floor, camera position and orbit target were identical before drawing and after both releases. This rules out a reset on every wall commit in that fixture; it does not explain the operator’s jump.

**Next · UI/UX:** Trace camera distance on 3D entry, palette/inspector resize and selection in a populated site. Check joined-height preview against the committed wall. Triage the six failures, preserving free-draw coverage for users who uncheck the aids; rerun the gate before review.

**Needed from Kirk:** Nothing now. The hands-on drawing report is in. The camera investigation does not depend on another screenshot or playthrough.

**Where:** Both repos use `feat/overview-walls`. [Slice and acceptance plan](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531) · [Studio design](../design.md) · [browser evidence at `b9f9d282`](https://github.com/KirkDiggler/rpg-dnd5e-web/issues/1531#issuecomment-7388066417). Operator preview: `localhost:3048`.

Update this snapshot in place when the state or next owner changes. The branch history carries earlier snapshots.
