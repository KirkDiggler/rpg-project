# Stock the ballroom bar from Tavern Essentials

Working brief for [World add-ons #977](https://github.com/KirkDiggler/rpg-project/issues/977) and [Asset discovery #1815](https://github.com/KirkDiggler/rpg-project/issues/1815). [Why share pieces?](README.md)

An author should be able to gather props while browsing, then furnish a region without having to reconstruct a search or find the right texture a second time. **The ballroom is the destination. Tavern Essentials describes a use, not a required region name.**

```mermaid
flowchart LR
    Library[Discover props and finishes] -->|Add a look| Palette[Ballroom palette]
    Collection[Tavern Essentials] -->|Copy some or all| Palette
    Palette -->|Save selected looks as| Other[New reusable collection]
    Palette -->|Choose references| Match[Goes well with]
    Match -->|Accept a suggestion| Palette
    Palette -->|Place or repeat| Scene[Independent placed props]
```

## One authoring session

1. Select **Ballroom**. Studio shows that destination while browsing. Open **Discover** and search collections for *Tavern Essentials*. There is no need to paint a new region around the bar.
2. Choose the dark cabinet, a rack and a mug. Add those three looks, not the rest of the collection. The palette changes; the scene remains empty. Browsing an alternate finish does not silently change a chosen one.
3. Use the cabinet and rack as references for **Goes well with**. The ballroom also contains a stage and dining tables; they should not have to influence the bar suggestions. Add a recommended bottle in the finish shown. A recommendation is never an automatic placement.
4. Return to the floor. The four looks are the working palette. Place the cabinet, repeat the mug six times, and leave the rack unused. Alter one mug’s finish. The five others and the palette choice stay unchanged.
5. Save and reopen the site. Select Ballroom again and recover the four choices, including the unused rack. Change regions and come back. The author should not need this browser’s search history or a live connection to the source collection to recover them.
6. Save just the bar selections as *Palace drinks service*. Use that collection in a receiving room at a different site. Editing it there does not alter the ballroom or *Tavern Essentials*.

## Three places to look

| Surface | Answers | A change here does not… |
|---|---|---|
| Reusable collection | What might I want for this purpose in any site? | Rewrite palettes that copied from it. |
| Region palette | What am I considering for this particular region? | Create, move or delete a placed prop. |
| Placed props | What is in the scene, where, and with which finish? | Consume or redefine a palette entry. |

## Proposed boundaries to test

- Address the palette by site and stable region identity. A rename keeps the palette. A different region called Ballroom does not inherit it. Never key it solely by the displayed name.
- Copy a model ref plus the selected surface/material choices. Original means no override. Two finishes of one model can coexist. Adding the same look twice, including through overlapping collections, should not duplicate the card. Placement count is independent.
- Resolve choices against the installed catalog. Keep unavailable choices identifiable; do not silently substitute Original. A library-only discovery result can lead to a request, not a broken placement. Copying selections conveys no licensed source files or private inventory.
- Keep palette intent with the authoring document, separate from gameplay regions and captured props. A site without palette data opens normally. Embeddings, rankings and browser pins are not save data. The collection shelf and the site have different lifetimes.
- Keep a source revision and credit when a selection comes from a shared offer. Two collections contributing the same look should not lose their distinct origins. Locally selected looks do not need an invented publisher.

## What to prove before building a sharing service

Walk the session above in an isolated Studio site. Include a region rename, an unavailable finish, an older site, and a fresh browser reopening the saved site. Confirm that editing or deleting the original collection leaves the saved palette and placed objects intact. With similarity unavailable, the author can still browse, add and place. The practical judgment is whether the author can move from discovery to placement without losing the destination or the chosen finish.

Studio’s existing prop drawers are browser-local lists of model refs. They are useful for personal organization but cannot by themselves preserve the exact finish or travel with a site. Region presentation and placed prop overrides provide existing boundaries to inspect; the save round trip and collection storage location need verification before choosing a wire format. Preserve existing personal drawers rather than quietly reinterpreting them as region data.

## Later, not prerequisites

An approved furnished room can illustrate how spacing, repetition and walkable gaps work together. A palette alone cannot: the unused rack and the six mugs are counterexamples. Future placement assistance could propose a starting arrangement for the author to preview, change or reject. This brief does not authorize generating layouts, collecting training examples, inferring author consent, or publishing sites. Community browsing, sharing permissions and updates belong to the [wider idea](README.md).
