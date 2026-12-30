# Run — 2026-12-30 — Player bodies

[Story #1971](https://github.com/KirkDiggler/rpg-project/issues/1971). Base: `main` at [`bcf65f7`](https://github.com/KirkDiggler/rpg-project/commit/bcf65f7).

## Shipped

- Design and progress map for a separate player body choice — [story](https://github.com/KirkDiggler/rpg-project/issues/1971).

## Decided

- Kirk approved the preview without hairstyle or facial hair exclusions. Keep the selection cosmetic and independent of later movement styles — [direction](https://github.com/KirkDiggler/rpg-project/issues/1971).

- Keep player identity in public Customization because the NPC appearance reference selects a different model path — [roster](https://github.com/KirkDiggler/rpg-project/issues/1978).
- Use a plain string because empty and omitted both select the original body; hair still distinguishes default from explicit none — [protocol](https://github.com/KirkDiggler/rpg-api-protos/pull/494).

## Found

- The preview has 48 female candidates and 2,688 matching hair and beard bindings. This is not a production release — [scope](https://github.com/KirkDiggler/rpg-project/issues/1971).

## Mistaken

- A direct part swap is insufficient: the newer individual source pieces require transforms and a mapping to the existing player rig — [preview](https://github.com/KirkDiggler/rpg-project/issues/1971).
