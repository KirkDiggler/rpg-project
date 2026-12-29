# Every class, level 1 to 3, as rows

Working document for [design.md](design.md). Each row is what an author would
write: a level, and what it brings. The edition picks in
[edition-picks.md](edition-picks.md) are applied.

Hit points, proficiencies and starting equipment come with every class at
level 1 and are left out. One subclass per class is shown, the one in the open
rules, plus the cleric domains that have a feature at these levels.

**The rules text here is written from memory of the books and is unchecked.**
Check each row against the open rules before it is built. "Ready" is a reading
that the status words can say the row today; nothing was compiled.

## What a row waits on

| Mark | Meaning | Rows |
|---|---|---|
| pool | A use count the feature spends and gets back (rpg-project#1947) | 26 |
| choice | A choice at a level whose pick brings things | 23 |
| pressed feature | A feature the player presses on their turn that pays for an effect | 19 |
| casting | Casting beyond level 1 spells from level 1 slots: its own story, rpg-project#1951 | 16 |
| subclass rows | A subclass that brings rows of its own | 12 |
| target or amount | The player names a target or an amount when answering | 8 |
| number | A number or question the rules cannot read yet: proficiency bonus, speed, creature type, temporary hit points | 8 |
| ready | Can be written today | 8 |
| look first | Not clear from one read | 6 |
| second body | A second stat block the character becomes or commands | 2 |

There are 77 rows. A row can wait on more than one thing.

## Barbarian

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Rage | Two uses, three at level 3, back on a long rest. A bonus action and one use: raging for a minute. More melee damage, resistance to weapon damage, advantage on Strength checks and saves. | **pressed feature**, **pool** |
| 1 | Unarmored Defense | Without armor, AC is 10 plus Dexterity plus Constitution. | **ready** |
| 2 | Reckless Attack | On the first attack of the turn, choose: advantage on Strength melee attacks this turn, and attacks against you have advantage until your next turn. | **look first**, (an offer raised by declaring an attack) |
| 2 | Danger Sense | Advantage on Dexterity saves against effects you can see. | **ready** |
| 3 | Choice: a path | The pick brings the path's features. Berserker brings Frenzy. | **choice**, **subclass rows** |
| 3 | Berserker: Frenzy | While raging, a bonus-action melee attack each turn. When the rage ends, one level of exhaustion. | **pressed feature**, (exhaustion) |

## Bard

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Spellcasting | Two cantrips, four spells known, slots, cast with Charisma. | **casting** |
| 1 | Bardic Inspiration | Uses equal to the Charisma modifier, back on a long rest. A bonus action and one use, pick an ally within 60 feet: they hold a d6 for ten minutes and may add it to one roll. | **pressed feature**, **target or amount**, **pool** |
| 2 | Jack of All Trades | Half the proficiency bonus on checks made without proficiency. | **number**, (proficiency bonus) |
| 2 | Song of Rest | Allies who spend hit dice at a short rest regain an extra 1d6. | (hit dice spent at a short rest) |
| 3 | Choice: Expertise | Two skills. The proficiency bonus is doubled for them. | **choice** |
| 3 | Choice: a college | Lore brings three more skills, picked, and Cutting Words. | **choice**, **subclass rows** |
| 3 | Lore: Cutting Words | When a creature within 60 feet makes an attack, check or damage roll: a reaction and one inspiration use subtracts the die. | **pool**, **look first**, (an offer on someone else's roll) |

## Cleric

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Spellcasting | Three cantrips, prepared spells, slots, cast with Wisdom. | **casting** |
| 1 | Choice: a domain | The pick brings the domain's spells, proficiencies and feature. | **choice**, **subclass rows** |
| 1 | Life: Disciple of Life | Healing spells heal an extra 2 plus the spell's level. | **casting**, (a status that changes a cast) |
| 1 | Light: Warding Flare | Uses equal to the Wisdom modifier, back on a long rest. When attacked by a creature you can see within 30 feet: a reaction and one use gives that attack disadvantage. | **pool**, (the offer itself is ready) |
| 1 | Tempest: Wrath of the Storm | Uses equal to the Wisdom modifier, back on a long rest. When hit by a creature within 5 feet: a reaction and one use deals 2d8, Dexterity save for half. | **pool**, (the offer itself is ready) |
| 2 | Channel Divinity | One use, back on a short or long rest. The options below share it. | **pool** |
| 2 | Turn Undead | An action and the use: undead within 30 feet make a Wisdom save or are turned for a minute. | **pressed feature**, **pool**, **number**, (creature type) |
| 2 | Life: Preserve Life | An action and the use: heal five times the cleric level, split among creatures within 30 feet. | **pressed feature**, **target or amount**, **pool** |

## Druid

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Spellcasting, Druidic | Two cantrips, prepared spells, slots, cast with Wisdom. A secret language. | **casting** |
| 2 | Wild Shape | Two uses, back on a short rest. An action and one use: become a beast you have seen. Its hit points replace yours. | **second body**, **pressed feature**, **pool** |
| 2 | Choice: a circle | Land brings a bonus cantrip, picked, and Natural Recovery. | **choice**, **subclass rows** |
| 2 | Land: Natural Recovery | Once a day at a short rest, pick spent slots to recover, up to half the druid level in total. | **pressed feature**, **target or amount**, **pool** |
| 3 | Land: circle spells | Pick a land. Two spells for it are always prepared. | **choice**, **casting** |

## Fighter

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Choice: a fighting style | The pick brings its status. | **choice** |
| 1 | Second Wind | One use, back on a short rest. A bonus action and the use heals 1d10 plus fighter level. | **pressed feature**, **pool** |
| 2 | Action Surge | One use, back on a short rest. The use gives one more action this turn. | **pressed feature**, **pool**, **look first**, (a step that hands back an action) |
| 3 | Choice: an archetype | Champion brings Improved Critical. | **choice**, **subclass rows** |
| 3 | Champion: Improved Critical | Weapon attacks crit on a 19 or 20. | **ready** |

## Monk

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Unarmored Defense | Without armor, AC is 10 plus Dexterity plus Wisdom. | **ready** |
| 1 | Martial Arts | Dexterity for monk weapons, a d4, and a bonus-action unarmed strike after the Attack action. | **ready** |
| 2 | Ki | Points equal to the monk level, back on a short rest. | **pool** |
| 2 | Flurry of Blows | After the Attack action, a bonus action and one ki: two unarmed strikes. | **pressed feature**, **pool** |
| 2 | Patient Defense | A bonus action and one ki: Dodge. | **pressed feature**, **pool** |
| 2 | Step of the Wind | A bonus action and one ki: Disengage or Dash, and jumps are doubled. | **pressed feature**, **pool** |
| 2 | Unarmored Movement | Ten more feet of speed without armor. | **number**, (speed) |
| 3 | Deflect Missiles | When hit by a ranged weapon attack: a reaction lowers the damage by 1d10 plus Dexterity plus monk level. At zero, one ki throws it back. | **pool**, **look first**, (lowering a blow by a rolled amount) |
| 3 | Choice: a tradition | Open Hand brings Open Hand Technique. | **choice**, **subclass rows** |
| 3 | Open Hand Technique | On a Flurry hit, pick one: knock prone, push 15 feet, or deny reactions. | **target or amount** |

## Paladin

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Divine Sense | Uses equal to 1 plus the Charisma modifier, back on a long rest. An action and one use: know celestials, fiends and undead within 60 feet. | **pressed feature**, **pool**, **number**, (creature type) |
| 1 | Lay on Hands | Points equal to five times the paladin level, back on a long rest. An action, touch a creature, pick how many points: heal that much. | **pressed feature**, **target or amount**, **pool** |
| 2 | Choice: a fighting style | The pick brings its status. | **choice** |
| 2 | Spellcasting | Prepared spells and slots, cast with Charisma. | **casting** |
| 2 | Divine Smite | On a melee hit, spend a spell slot: 2d8 more damage, more for a higher slot, more against undead and fiends. | **pool**, (a cost that is a spell slot), **number**, (creature type) |
| 3 | Divine Health | Immune to disease. | **look first**, (disease does not exist) |
| 3 | Choice: an oath | Devotion brings its oath spells and two Channel Divinity options. | **choice**, **subclass rows**, **casting** |
| 3 | Devotion: Sacred Weapon, Turn the Unholy | One Channel Divinity use, back on a short rest. An action and the use: add Charisma to attack rolls for a minute, or turn fiends and undead. | **pressed feature**, **pool** |

## Ranger

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Favored Enemy (2024) | Hunter's Mark is always prepared. Two free casts, back on a long rest. | **pool**, **casting**, (a cast paid from a pool) |
| 2 | Choice: Deft Explorer (2024) | Expertise in one skill, picked, and two languages, picked. | **choice** |
| 2 | Choice: a fighting style | The pick brings its status. | **choice** |
| 2 | Spellcasting | Two spells known and slots, cast with Wisdom. | **casting** |
| 3 | Primeval Awareness | Spend a slot to sense kinds of creature within a mile. | **look first**, **number**, (creature type) |
| 3 | Choice: an archetype | Hunter brings Hunter's Prey. | **choice**, **subclass rows** |
| 3 | Choice: Hunter's Prey | Pick one. Colossus Slayer: 1d8 more, once a turn, against a hurt target. Giant Killer: a reaction attack when a Large creature attacks you. Horde Breaker: one more attack against a second creature beside the first. | **choice**, (Colossus Slayer itself looks ready) |

## Rogue

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Choice: Expertise | Two skills. The proficiency bonus is doubled for them. | **choice** |
| 1 | Sneak Attack | Once a turn, 1d6 more, 2d6 at level 3, with a finesse or ranged weapon when you have advantage or an ally is beside the target. | **ready** |
| 1 | Thieves' Cant | A secret language. | **ready** |
| 2 | Cunning Action | A bonus action to Dash, Disengage or Hide. | **pressed feature** |
| 3 | Choice: an archetype | Thief brings Fast Hands and Second-Story Work. | **choice**, **subclass rows** |
| 3 | Thief: Fast Hands, Second-Story Work | Cunning Action can also use an object or tools. Climbing costs no extra movement; jumps go further. | **pressed feature**, **number**, (speed) |

## Sorcerer

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Spellcasting | Four cantrips, two spells known, slots, cast with Charisma. | **casting** |
| 1 | Choice: an origin | Draconic brings an ancestor, picked, and Draconic Resilience. | **choice**, **subclass rows** |
| 1 | Draconic Resilience | One more hit point per level. Without armor, AC is 13 plus Dexterity. | **ready** |
| 2 | Font of Magic | Sorcery points equal to the sorcerer level, back on a long rest. A bonus action turns points into a slot or a slot into points. | **pressed feature**, **target or amount**, **pool** |
| 3 | Choice: Metamagic | Pick two. Each spends points to change a cast, such as casting as a bonus action. | **choice**, **pool**, **casting**, (a status that changes a cast) |

## Warlock

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Pact Magic | One slot, two at level 2, back on a short rest. The slot's level rises to 2 at level 3. | **casting**, **pool** |
| 1 | Choice: a patron | The Fiend brings Dark One's Blessing and more spells to pick from. | **choice**, **subclass rows** |
| 1 | Fiend: Dark One's Blessing | When you drop a hostile creature to zero: temporary hit points equal to the Charisma modifier plus warlock level. | **number**, (temporary hit points) |
| 2 | Choice: Eldritch Invocations | Pick two. For example, add Charisma to Eldritch Blast damage, or cast Mage Armor at will. | **choice**, **casting** |
| 3 | Choice: a Pact Boon | Blade: a summoned weapon. Chain: a familiar. Tome: three cantrips. | **choice**, **second body**, (for Chain) |

## Wizard

| Level | Feature | What it brings | Waits on |
|---|---|---|---|
| 1 | Spellcasting | Three cantrips, a spellbook of six spells, prepared spells, slots, rituals, cast with Intelligence. | **casting** |
| 1 | Arcane Recovery | Once a day at a short rest, pick spent slots to recover, up to half the wizard level in total. | **pressed feature**, **target or amount**, **pool** |
| 2 | Choice: a tradition | Evocation brings Sculpt Spells. | **choice**, **subclass rows** |
| 2 | Evocation: Sculpt Spells | When you cast an evocation spell, pick creatures in it that take no damage. | **casting**, **target or amount** |
| 3 | Level 2 spells | Two more spells in the book, one level 2 slot pool. | **casting** |
