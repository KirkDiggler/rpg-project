# Returning to a feature

A feature has one readable return point: `status.md` beside its design and plan. Read it to answer “what can I try?” and “is anyone waiting on me?” Edit it on the feature branch; ordinary Git history records the changes without a chain of status comments. Keep a final snapshot when the feature merges.

For example, a web gate runs while Kirk is away. The builder names the action **inspect the gate**, registers the job, then releases the conversation. Pi displays the card while the shell runs. An exit code (including failure) wakes the owning session once. The builder reads the log, takes the agreed next step, and updates the card. Nothing asks Kirk for permission just because the gate finished. Conversely, if the card says a judgment is his, a completed test does not overrule that.

The card belongs to the feature, not to Pi. A session binding, the local job receipt, and the acknowledgement belong to the runtime; losing a runtime does not lose the goal. A team reviewer’s native completion already wakes its parent, so it needs no second receipt. A closed application is not a scheduler: resume the same session to reconcile a late result.

[Design](design.md) · [Plan](plan.md) · [Current status](status.md) · [Operator guide and commands](https://github.com/KirkDiggler/game-dev/blob/84f5f3d425893bf191d2aec5726ac33699c04ae1/docs/goal-wake.md).
