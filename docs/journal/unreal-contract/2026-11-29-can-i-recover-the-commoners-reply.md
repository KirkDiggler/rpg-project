# 2026-11-29 — Can I recover the Commoner’s reply after the world takes its turn?

[Commoner experiment](https://github.com/KirkDiggler/rpg-project/issues/1355) · [player contract story](https://github.com/KirkDiggler/rpg-project/issues/1351)

## Question

If I miss one sentence in the castle, can a small cue take me to what I actually heard, including the check that preceded it, without leaving my seat?

## Evidence

On `local/ue-play`, Mira chose **Say → Commoner → “What’s all the bustle?”**. Her seated `GetStory` response and the live Unreal reader agreed on three entries. Their delivery IDs differed; all carried act tag `speak:01M8MC7T105A7AP950YB5ZRJQ6`.

| Entry, in order | What Mira received |
|---|---|
| Mira’s line | The selected words; persuasion `1d20-1`, kept face `19`, modifier `−1`, total `18`, DC `5`, `beaten: true` |
| The table’s answer | Commoner, `5` on `d100`; no further spoken words in this entry |
| The Commoner’s speech | “Feast for the whole court tonight — they’ll want players.” No roll on the reply |

The first preview showed the last three described acts. After the speech, the same story page included ten moves and sixteen `time` table answers. Selecting the newest cue opened the turnkey’s table result, not the conversation. With patrol traffic excluded from shortcuts, selecting **Commoner · Speech** opened the reply; expanding the persuasion row showed `19` and `−1`. Esc restored the cue list with no new verb in the client log. A second run without the private cue widget showed the fresh total `17`, not the prior seat’s `18`. These were driven client checks, not Kirk’s playtest. Licensed frames stay local.

In his own playtest, Kirk [talked his way through the gate](https://github.com/KirkDiggler/rpg-project/issues/1355#issuecomment-7261569392) and found [**Just happened** useful](https://github.com/KirkDiggler/rpg-project/issues/1355#issuecomment-7261642536). The rough part he identified was overall sizing on his high-resolution monitor. He wants to settle the interaction structure before the visual pass.

## Interpretation

For this exchange the shipped contract was sufficient. The first loss was at the Unreal adapter: it turned a roll into a headline. The second was a presentation choice: “last three deliveries” did not mean “three outcomes worth recovering.” Fixing the shortcuts did not require deleting the later deliveries, inferring visibility, changing the schema or combining the two dice.

This says nothing yet about when movement should reveal a hex or when a fall should appear on the board. [The earlier timing question](2026-11-29-when-does-a-walk-reveal-the-room.md) still needs its own trace.

## Next

Keep the compact cue that opens into history. Kirk’s report supports that interaction; it does not say whether he distinguished the persuasion check from the table pick. That narrower question stays on the [operator checklist](https://github.com/KirkDiggler/rpg-project/issues/1352), not on a list of sizing fixes.
