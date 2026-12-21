# Who is at the Lady’s Favor table?

[World Cast](../README.md) · [Design](design.md) · [Walkthrough](README.md)

Working notes, not requirements. Start in the [keep’s mess hall](../../keep-dungeon/design.md#mess-hall-and-ladys-favor). The table has seats for a noble, an off-duty guard, a merchant and the players. What would make it easy to put people there who are worth talking to?

## A library for people, not just models

The first cut put outfit choices in the placement sidebar. The operator’s distinction changes the unit of work: “the cast is the full thing creating the cast members that are in the world, what they look like and how they act”.

Borrow the prop library’s rhythm: browse, inspect, customize, collect, then place. Change what the collection means. A shelf goes into Kitchen / larder. A person joins the site’s cast. The merchant can be at the table tonight and in the courtyard tomorrow.

- **Asset Library → Cast:** search bodies and existing people on the left. Orbit the animated person in the middle. Try supported looks and motions by thumbnail without losing the camera. On the right, see who they are, what they carry, what they say and how they respond. Keep the current role’s collection visible below.
- **Encounter → Cast:** see the people in each role, their explicit assignments, individual differences and where they are placed. Jump to the same person rather than reconstructing them in a second form.
- **3D:** keep two lists, Regions and Cast roles. Pick a particular person or keep placing from a shuffled collection. Select someone already on the map to name them, add a line or return to their full editor.

## Three experiments for the author

**A banquet without twelve costume edits.** Collect only the noble looks you like, across several bodies. Keep the burgundy jacket in two complexions, skip the green one. Deal guests from that list. Give the host a specific look. Shuffle the others again without moving their seats or changing their stories.

**The merchant is an assassin.** Start from a merchant at the table. Name this one Aldric. Add a greeting about the price of wool and a private line for someone who knows the right phrase. Give him assassin rules and a behaviour that responds to relevant intel. A drinking animation neither consumes a drink nor makes him friendly. Changing his coat must not change his assignment.

**One leader, not ten copies of the captain.** Assign the same patrol routine and conversation to ten guards. Add leadership just to one. Change the shared patrol route, then remove Patrol from one guard. Can the author see why the route edit affects everyone using Patrol but removing an assignment affects only one person?

## Compose first, experiment with pieces later

The first sketch gave roles inherited defaults. The operator’s direction is “being explicit in the assignments is def the way to start”. Try assembling the captain from complete, reusable behaviours first.

Suppose the captain needs only the alarm response from a larger routine. Is that response useful enough to become a shared behaviour in its own right? Or does the author want an independent copy of a few steps? Try a real example before choosing. Neither extraction nor partial links are required for the first editor.

## Things to try before freezing the interaction

- Contrast “Remove from this person” with “Edit shared behaviour”. Show who uses the definition before changing it.
- Try a name suggested from the placement, such as “East gate guard”. Does moving the person keep the name? Never silently rename a deliberately named person.
- Compare a pinned portrait beside the shuffle pool with a separate named-people strip. A name alone may not mean “exclude this person from a costume shuffle”.
- Let the author inspect which behaviour requested an action after intel arrived. Use the engine’s explanation, not a simulated second answer in the editor.

A useful test: change the cast while the table stays furnished, then change the furniture without losing the cast. Save, reopen and play. Can the author still identify the same three people and explain their differences?
