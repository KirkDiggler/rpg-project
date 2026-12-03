# Goal Wake implementation plan

**Goal:** Turn the feature card into a useful return point without requiring the operator to restart agreed work.

**Architecture:** Keep prose here. Put the opt-in extension, local delivery adapter and tests in `game-dev`. Pi owns sessions and model turns; the extension observes the card and receipts, not the gameplay repos or GitHub.

**Tech stack:** Pi 1.7 extension API, Git, Node built-ins and `node:test`. [Design](design.md) · [implementation issue](https://github.com/KirkDiggler/game-dev/issues/145).

- [x] Test an active card and a completed receipt. Show that a paused, human-owned, completed or already-handled action produces no turn.
- [x] Bind one card, show it in Pi, deliver the two wakes and recover after resume. Respect abort, session replacement and loss of the branch.
- [x] Exercise a real Pi process without a paid model or changes to the operator’s config. Publish the operating instructions and a feature card for the walls pilot.
