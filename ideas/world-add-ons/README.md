# Share a piece, keep the work it becomes

Working idea for [World add-ons #977](https://github.com/KirkDiggler/rpg-project/issues/977). The first worked example is [a collection of props for a ballroom bar](prop-collections.md).

One author builds a convincing tavern. Another needs a bar in a ballroom. A third wants the bartender’s behaviour but none of the furniture. **The unit of sharing is the piece someone wants to reuse, not necessarily the whole site.** Someone who never builds an adventure can still contribute to many of them.

```mermaid
flowchart LR
    A[Author names a piece] --> R[Offer a revision]
    R --> D[Another author inspects it]
    D --> C[Copy permitted selections]
    D --> B[Use a version with its inputs filled in]
    C --> W[Independent authored work]
    B --> W
    W --> F[Offer a remix with credit]
    R --> U[Offer a later revision]
    U --> V[Preview changes before accepting]
    V --> W
```

## What a recipient needs to know

An author should be able to answer four questions before taking a piece:

- **What am I getting?** Show the kind, a name and a useful preview. A prop collection shows the actual finishes. A machine bundle shows the behaviour it supplies and the inputs the author fills in.
- **What comes with it?** Distinguish included pieces from requirements the destination must satisfy. Show missing dependencies and incompatible revisions before changing the destination.
- **Who made it, and may I adapt it?** Preserve the original creator, the revision taken and the authors of later changes. Credit is not permission. Reading, copying, editing a shared original and publishing a remix are different actions.
- **What happens tomorrow?** Another author editing or withdrawing an offer should not rewrite a saved encounter. A reference to the origin helps explain the work; it is not an instruction to fetch the latest version during play.

## Common actions, different content

| Piece | What another author takes | What stays with its owner |
|---|---|---|
| Prop collection | Some or all model and finish choices | The asset provider resolves models and material bindings. |
| NPC machine bundle | Behaviour definitions and declared inputs | The behaviour system checks bindings and runs the machine. |
| Status effect bundle | Related effect definitions and their requirements | The rules system decides what the effects mean. |
| Encounter | An editable starting encounter and its resolved dependencies | Encounter authoring validates the result; play uses its captured version. |

The common part is how authors find, inspect, take, credit and adapt work. It does not require every kind to use one payload format. A bundle can name related pieces without making a table depend on a bartender. A recipient taking only the bartender still needs the effects that behaviour actually references.

## Copying and taking updates

The ballroom author takes three selections from *Tavern Essentials*. That is a copy, not a subscription. Later changes to the collection do not add a fourth prop to the ballroom or remove a placed mug.

A patrol that declares a route input illustrates a different use. Filling in a route can keep the patrol eligible for a proposed update. Changing the patrol’s decisions makes a separately maintained version. In either case the author needs to see what changes, check the result in their own site and explicitly accept it. A failed check leaves the working version alone.

The [Studio design](../encounter-studio/design.md) already distinguishes a named reusable piece from its inputs (R35) and establishes world and owner boundaries for encounter saves (R20–R21). Those boundaries do not grant permission to publish another author’s work across worlds. Visibility, redistribution rights, version locking, dependency resolution and update previews need their own design before a shared shelf opens.

## Where to start

Start by letting the same author reuse **selected appearances** across regions and sites. The ballroom example tests whether authors can take part of a collection, change it and keep working independently. It needs neither community publishing nor a universal dependency resolver. A later sharing service should have to supply a permitted collection revision, not take over how Studio places a prop.
