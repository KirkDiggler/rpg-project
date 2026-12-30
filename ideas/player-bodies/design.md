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

## Law

**R1.** Body is a cosmetic choice, not a rules attribute. The outfit, hair, beard and colors remain independent. Movement styles are separate.

**R2.** The private provider declares defaults by race and body. The client resolves an absent facial-hair slot against that catalog: clean-shaven for the female body, the existing racial default otherwise. A body switch never writes `none` into an absent slot or removes an explicit beard. Every whole-appearance writer carries `body_ref` through unrelated edits. Public player identity uses `Customization.body_ref`, never the authored NPC `appearance_ref`.

Use the existing customization path, not a new character kind or an inference from a hairstyle. One optional opaque body reference selects a variant of the existing race/class recipe. The toolkit bounds the reference, the API transports it, and only the client resolves trusted catalog entries. Absent means the current appearance; old characters need no rewrite. The private provider owns meshes, binding proof and outfit masks. The client includes the resolved body in thumbnail and portrait identity. Preserve both hands and the downed pose on the same fitted skeleton.

## Rulings

| ID | Status | Scope | Ruled by | Date |
|---|---|---|---|---|
| R1 | Settled | No style restrictions by body | KirkDiggler | 2026-12-30 |
| R2 | Settled | Clean-shaven female default; explicit styles survive | KirkDiggler | 2026-12-30 |

## Open

No open product decisions. [Walkthrough](README.md) · [Delivery status](https://github.com/KirkDiggler/rpg-project/issues/1971).
