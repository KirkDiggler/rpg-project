# Player bodies

[Story #1971](https://github.com/KirkDiggler/rpg-project/issues/1971) · [Player walkthrough #1972](https://github.com/KirkDiggler/rpg-project/issues/1972)

```mermaid
flowchart LR
  Pick[Body thumbnail] --> Look[Character appearance]
  Look --> Draft[Draft and final sheet]
  Draft --> Public[Visible roster customization]
  Public --> Model[Same fitted body in play]
  Look --> Model
  Assets[Private race and class recipes] --> Model
  Model --> Portrait[Portrait and preview]
```

Kirk approved the private preview of the eight races and six classes and explicitly declined restrictions on styles by body. Body is a cosmetic choice, not a rules attribute. The outfit, hair, beard and colors remain independent. A clean-shaven start for a new female body must not erase an explicit beard. Movement styles are separate.

Use the existing customization path, not a new character kind or an inference from a hairstyle. One optional opaque body reference selects a variant of the existing race/class recipe. The toolkit bounds the reference, the API transports it, and only the client resolves trusted catalog entries. Absent means the current appearance; old characters need no rewrite. The private provider owns meshes, binding proof and outfit masks. The client includes the resolved body in thumbnail and portrait identity. Preserve both hands and the downed pose on the same fitted skeleton.

## Delivery

- [S1](https://github.com/KirkDiggler/rpg-project/issues/1973): JSON roundtrip through draft, finalization, strict and legacy character reads. Reject invalid input before replacing stored choices.
- [S2](https://github.com/KirkDiggler/rpg-project/issues/1974): add body references to the existing character and roster envelopes. No catalog logic in the protocol.
- Publish the verified private body recipes and outfit treatment; verify all attachments, race proportions and fallback behavior. Lab files are not a release.
- Carry body through additive character and roster contracts, sheet conversion and session projection. No paths in the protocol.
- Character creation, previews and play use one resolution rule. Prove an unseeded character can reopen, finish, join a teammate, fall, recover and reconnect. Only the operator’s walkthrough closes the story.
