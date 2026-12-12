# Goal Wake

## Shape

```mermaid
flowchart LR
  Card[Feature branch status.md] --> Pi[Owning Pi session]
  Gate[Registered job exit] --> Pi
  Idle[Settled and still owns next action] --> Pi
  Pi --> Turn[One bounded continuation]
```

## Law

The feature card is the shared record. It names goal, state, current evidence, next action and human input. Only `active` gives the agent the next move. A wake conveys a fact, not authorization for a new goal or permission to merge. A paused, human-owned or completed goal never wakes. One job receipt supersedes the idle nudge for that action. Without a new action or result the session shows the stall instead of asking the model again. A closed Pi does not run the agent; resuming the owning session reconciles local evidence. Receipt files and delivery bookkeeping are local, not task records.

## Rulings

| ID | Status | Scope | Ruled by | Date |
|---|---|---|---|---|
| R1 | settled | Named feature folder with one live card; Git carries history | KirkDiggler | 2026-12-03 |
| R2 | settled | Local completion and idle wake; no always-on scheduler | KirkDiggler | 2026-12-03 |

## Non-goals

No board, remote GitHub poller, global Pi configuration, daemon, or automatic commit/merge.
