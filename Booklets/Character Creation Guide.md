<!-- <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Manufacturing+Consent&family=Metamorphous&family=New+Rocker&family=Uncial+Antiqua&display=swap" rel="stylesheet">

<style>

body {
  /* font-family: -apple-system, BlinkMacSystemFont, "Segoe WPC", "Segoe UI", "Ubuntu", "Droid Sans", sans-serif, "Meiryo"; */
  font-family: "Metamorphous", system-ui;
    font-weight: 100;
    font-style: normal;
    font-size: 1.2em;
  background-color: hsl(34, 11%, 87%);
  margin-left: 5rem;
  margin-right: 5rem;
  line-height: 2rem;
}

h1, h2, h3, h4, h5, h6, b {
    color: #4b3a0d;
}

/* table {
  border: 2px solid rgb(114, 63, 5);
  border-collapse: collapse;
} */

ul {
  background: rgba(202, 202, 201, 0.16);
}

/* ul, li {
  border-radius: 1.05rem;
  margin:0.8em;
} */

img {
	border-radius: .45rem;
	box-shadow: .1em .1em 1em 0.05em rgb(80, 60, 23);
	padding: 0.2em;
	margin:0.8em;
}

h1 {
  text-align: center;
}

tr:nth-child(odd) {
  background-color: hsl(40, 27%, 96%);
}

tr:nth-child(even){background-color: #d8c0ac;}

tr:hover {background-color: #eed7b8;}

th {
  padding-top: 12px;
  padding-bottom: 12px;
  text-align: left;
  background-color: #ffe3b8;
  color: rgb(71, 40, 4);
}

strong {
  color: rgb(202, 117, 20);
}

a:link {
  color: rgb(187, 126, 33);
}

a:visited {
  color: #804d00;
}
a:hover {
  color: #ff9900;
}
a:active {
  color: #ffd900;
}

em, figcaption {
  color:rgb(71, 40, 4);
}

</style> -->

# Character Creation Guide

This reference guide provides an explanation on how to create your characters without need for the provided character sheets.

All characters combine their species with their profession, something the great sage Gigax calls Races & Classes.

<div class="page"/>

## Table of Contents

* [Base stats](#base-stats)
  * [HP](#hp)
  * [Armor Class](#armor-class)
  * [Saves](#saves)
  * [Money](#money)
  * [Inventory](#inventory)
  * [Starting Gear](#starting-gear)
* [Races](#races)
  * [Brownie](#brownie)
    * [Brownie Saves](#brownie-saves)
    * [Brownie Classes](#brownie-classes)
    * [Brownie Gear](#brownie-gear)
    * [Brownie Special Feature - Lock Picking](#brownie-special-feature---lock-picking)
    * [Brownie Special Feature - Talk To Animals](#brownie-special-feature---talk-to-animals)
    * [Brownie Special Feature - Frail Body](#brownie-special-feature---frail-body)
    * [Brownie Special Feature - Hard To Hit](#brownie-special-feature---hard-to-hit)
    * [Brownie Special Feature - Attack At A Distance](#brownie-special-feature---attack-at-a-distance)
  * [Dwarf](#dwarf)
    * [Dwarf Saves](#dwarf-saves)
    * [Dwarf Gear](#dwarf-gear)
    * [Dwarf Classes](#dwarf-classes)
    * [Dwarf Special Feature - Poison Immunity](#dwarf-special-feature---poison-immunity)
    * [Dwarf Special Feature - Dwarven Resilience](#dwarf-special-feature---dwarven-resilience)
    * [Dwarf Special Feature - See In The Dark](#dwarf-special-feature---see-in-the-dark)

<div class="page"/>

  * [Elf](#elf)
    * [Elf Saves](#elf-saves)
    * [Elf Classes](#elf-classes)
    * [Elf Gear](#elf-gear)
    * [Elf Special Feature - Resist Mental Manipulation](#elf-special-feature---resist-mental-manipulation)
    * [Elf Special Feature - Keen Senses](#elf-special-feature---keen-senses)
    * [Elf Special Feature - Keen Marksmanship](#elf-special-feature---keen-marksmanship)
  * [Human](#human)
    * [Human Saves](#human-saves)
    * [Human Classes](#human-classes)
    * [Human Gear](#human-gear)
    * [Human Special Feature - Manifestation Of Will Power](#human-special-feature---manifestation-of-will-power)
      * [Re-Roll Dice](#re-roll-dice)
    * [Human Special Feature - Mind Over Body](#human-special-feature---mind-over-body)
    * [Human Special Feature - Human Perseverance](#human-special-feature---human-perseverance)
    * [Human Special Feature - Human Intuition](#human-special-feature---human-intuition)
    * [Human Special Feature - Inspiring Determination](#human-special-feature---inspiring-determination)

<div class="page"/>

* [Classes](#classes)
  * [Fighter](#fighter)
    * [Fighter Gear](#fighter-gear)
    * [Fighter Boon - Enhanced Swordsmanship](#fighter-boon---enhanced-swordsmanship)
    * [Fighter Boon - Deadlier Combat](#fighter-boon---deadlier-combat)
    * [Fighter Boon - Attack Frenzy](#fighter-boon---attack-frenzy)
    * [Fighter Boon - Battlefield Resilience](#fighter-boon---battlefield-resilience)
    * [Fighter Boon - Overwhelming Blow](#fighter-boon---overwhelming-blow)
  * [Healer](#healer)
    * [Healer Gear](#healer-gear)
    * [Healer Boon - Innate Use Of Magic](#healer-boon---innate-use-of-magic)
    * [Healer Boon - Party Focused Scroll Casting](#healer-boon---party-focused-scroll-casting)
    * [Healer Boon - Improved Mending](#healer-boon---improved-mending)
    * [Healer Boon - Enhanced Antibodies](#healer-boon---enhanced-antibodies)
    * [Healer Boon - Potion Mixer](#healer-boon---potion-mixer)
    * [Healer Boon - Expert Field Medic](#healer-boon---expert-field-medic)
    * [Healer Boon - Knowledge Of Anesthetics](#healer-boon---knowledge-of-anesthetics)
    * [Healer Spell List](#healer-spell-list)
  * [Mage](#mage)
    * [Mage Gear](#mage-gear)
    * [Mage Boon - Universal Scroll Casting](#mage-boon---universal-scroll-casting)
    * [Mage Boon - Magic Scholar](#mage-boon---magic-scholar)
    * [Mage Boon - Magical Attunement](#mage-boon---magical-attunement)
    * [Mage Spell List](#mage-spell-list)

<div class="page"/>

  * [Paladin](#paladin)
    * [Paladin Gear](#paladin-gear)
    * [Paladin Boon - Resistant to Evil](#paladin-boon---resistant-to-evil)
    * [Paladin Boon - Holy Aura](#paladin-boon---holy-aura)
    * [Paladin Boon - Armor of Purity](#paladin-boon---armor-of-purity)
    * [Paladin Boon - Channel Divine Favor](#paladin-boon---channel-divine-favor)
    * [Paladin Boon - Purity Of Body](#paladin-boon---purity-of-body)
    * [Paladin Boon - Radiant Health](#paladin-boon---radiant-health)
    * [Paladin Boon - Call For Battle](#paladin-boon---call-for-battle)
    * [Paladin Boon - Preserve Good](#paladin-boon---preserve-good)
    * [Paladin Boon - Rigid Resilience](#paladin-boon---rigid-resilience)
    * [Paladin Boon - Inflexible Diplomacy](#paladin-boon---inflexible-diplomacy)
    * [Paladin Boon - Self Sacrifice](#paladin-boon---self-sacrifice)
  * [Ranger](#ranger)
    * [Ranger Gear](#ranger-gear)
    * [Ranger Boon - Adept Explorer](#ranger-boon---adept-explorer)
    * [Ranger Boon - Situational Awareness](#ranger-boon---situational-awareness)
    * [Ranger Boon - Expert Marksmanship](#ranger-boon---expert-marksmanship)
    * [Ranger Boon - Bow mastery](#ranger-boon---bow-mastery)
    * [Ranger Boon - Ambidextrous](#ranger-boon---ambidextrous)
    * [Ranger Boon - Basic Medical Knowledge](#ranger-boon---basic-medical-knowledge)
    * [Ranger Boon - Basic field medic training](#ranger-boon---basic-field-medic-training)
    * [Ranger Boon - AntiVenom Treatment](#ranger-boon---antivenom-treatment)
    * [Ranger Boon - Animal Empathy](#ranger-boon---animal-empathy)
    * [Ranger Boon - Ranger Reconnaissance](#ranger-boon---ranger-reconnaissance)

<div class="page"/>

  * [Rogue](#rogue)
    * [Rogue Gear](#rogue-gear)
    * [Rogue Boon - Expert Explorer](#rogue-boon---expert-explorer)
    * [Rogue Boon - Sneak Attack](#rogue-boon---sneak-attack)
    * [Rogue Boon - Deadly Sniper](#rogue-boon---deadly-sniper)
    * [Rogue Boon - Magical Item Use](#rogue-boon---magical-item-use)
    * [Rogue Boon - Rogue Reconnaissance](#rogue-boon---rogue-reconnaissance)
    * [Rogue Boon - Finishing Blow](#rogue-boon---finishing-blow)

<div class="page"/>

## Base stats

These generic stats are what you use when creating different characters, some [races](#races) & [classes](#classes) will require adjusting these values.

### HP

How resilient to damage your character is. The base HP for characters is *(1d6+3)* HP on their first level plus an additional *1d6* HP each level.

### Armor Class

Equipping armor is vital to surviving your adventures. You subtract the damage you receive by the total amount of armor class or "*AC*" you have. Your maximum armor is determined by the armor you can equip yourself with. Though there are some restrictions on who can use certain gear (see [races](#races) & [classes](#classes)).

<div class="page"/>

### Saves

<figure>
  <center><img src="../Images/brownie-dex-save.png" height="400" alt="A brownie is joyously avoiding a dangerous hazard."></center>
  <i><center><figcaption>There are many dangers that require extraordinary maneuvers to overcome.</figcaption></center></i>
</figure>

A save is thrown when an extraordinary feat must be accomplished (such as avoiding a deadly trap).

All characters have 3 types of saves:

* **Body**: Used for resisting (fort), as well as raw physical prowess (strength).
* **Dex**: Dexterity saves are used for acrobatics, fine motor skills, sneaking and other skills that require fine control over the body or quick reaction.
* **Magic**: Magic saves are used for magical attunement when resisting or tapping into magic as well as transcendental experiences such as spiritual, will power, intellectual, etc.

*The baseline for all saves is 4.*

When asked to roll for a save a *d6* is thrown, if the value is equal to or greater than the character's save the save is successful otherwise it fails.

While saves generally require a roll of *4* or greater, some races have bonuses and penalties that will change this amount. So be sure to account for these bonuses and penalties in your character sheet.

### Money

The currency of this game is gold, and "*g*" is the unit. Your character starts out with *1d6\*20*g and will gain more gold from completing quests and selling items. You'll use this to purchase items, use services and even bribe receptive monsters into giving you information.

### Inventory

Your cargo capacity. Each character has 10 available inventory slots, so long as they don't fatigue.

### Starting Gear

You start out with 5 torches and rations.

## Races

There are 4 races of adventurers available:

* [Brownie](#brownie)
* [Dwarf](#dwarf)
* [Elf](#elf)
* [Human](#human)

Each has its own strengths and weaknesses and all have something valuable to contribute.

### Brownie

<figure>
  <center><img src="../Images/brownie.png" height="400" alt="A brownie looks with great determination."></center>
  <i><center><figcaption>Every party can benefit from a brownie's perspective.</figcaption></center></i>
</figure>

Brownies are shorter than dwarfs and about as slender as elves.

#### Brownie Saves

Brownies are more fragile than the other races, they take *+1* penalty on *body saves* (meaning you must roll 5 or higher to succeed on a body save), but get a *-1* boon on *dex saves* (meaning rolling a *3* or higher is a successful dex save).

<div class="page"/>

#### Brownie Classes

Brownies can't be healers, however they can be any other Class.

#### Brownie Gear

Brownies can't use two handed weapons, but they can use single handed weapons or ranged weapons for attack.

For armor, warriors can use Chainmail, while other classes can only use a Brigandine; but no standard shields or helmets.

#### Brownie Special Feature - Lock Picking

Brownies they are very nimble with their fingers and have a knack for locks, getting a *+1* on lock-picking throws.

#### Brownie Special Feature - Talk To Animals

Additionally they’re able to engage in conversation with animals. If you have a brownie on your party, whenever you meet an animal, it may react in a non-hostile manner. Note that any animal that is "*Persuadable*" will accept rations as a bribe instead of money (though some might ask for both).

<div class="page"/>

#### Brownie Special Feature - Frail Body

Their bodies are somewhat fragile starting with *+1 HP* instead of *+3HP*, and deduct a *-1 HP* from each level up.

#### Brownie Special Feature - Hard To Hit

Given their smaller stature they are very hard to actually hit by an opponent, starting with a *+1 AC* and gaining an additional *+1 AC* per level.

#### Brownie Special Feature - Attack At A Distance

Using a bow grants them an additional *1 AC* on top of ranged weapon bonuses.

<div class="page"/>

### Dwarf

<figure>
  <center><img src="../Images/dwarf.png" height="400" alt="A resolute dwarf."></center>
  <i><center><figcaption>A dwarf peers into the entrance with steadfast determination.</figcaption></center></i>
</figure>

Dwarfs are hardier than their peers, but not as dexterous.

#### Dwarf Saves

Their resilient body grants them a *-2* boon to body saves (meaning that rolling a *2* or greater is considered a successful body save), but their stubby limbs impose on them a *+1* penalty to dex (meaning you must roll *5* or higher to succeed on a *dex save*).

#### Dwarf Gear

They are limited only by their Class.

#### Dwarf Classes

They can be any Class.

#### Dwarf Special Feature - Poison Immunity

They are almost entirely immune to poison, there are rumors of certain beings able to poison dwarfs but those rumors are generally dismissed.

#### Dwarf Special Feature - Dwarven Resilience

Dwarfs have *+1 HP* each level.

#### Dwarf Special Feature - See In The Dark

Dwarfs don't need to use torches to see (technically a purely dwarven party would not need torches). This can have some advantages in certain unconventional situations.

<div class="page"/>

### Elf

<figure>
  <center><img src="../Images/elf.png" height="400" alt="An inquisitive Elf waits eagerly."></center>
  <i><center><figcaption>Elves have many innate advantages that could be beneficial to a party.</figcaption></center></i>
</figure>

Dexterous and magically inclined but not as resilient as humans.

#### Elf Saves

Elves have a fragile body, hence they start with *+2HP* instead of *+3HP* and gain a *+1* penalty to their *body saves* (meaning you must roll *5* or higher to succeed on a body save). However they have unusual dexterity and magical attunement, and gain a *-1* boon on *dex saves* and  also another *-1* boon on *magic saves* (meaning rolling a *3* or higher is a successful dex or magic save).

#### Elf Classes

They can be any Class.

#### Elf Gear

They are limited only by their Class.

#### Elf Special Feature - Resist Mental Manipulation

This magical affinity also makes them immune to magical compulsion and mental manipulation (such as being mesmerized or hypnotized).

#### Elf Special Feature - Keen Senses

Elven keen senses give them an edge when detecting secrets. Elves get a *+1* to search rolls.

#### Elf Special Feature - Keen Marksmanship

Elven keen senses give them an edge when wielding a ranged weapon gaining an accuracy on par with two handed weapon wielders.

<div class="page"/>

### Human

<figure>
  <center><img src="../Images/human.png" height="400" alt="A confident and satisfied human."></center>
  <i><center><figcaption>Ingenious and determined, humans can turn the tide of events at the last minute.</figcaption></center></i>
</figure>

Humans are set apart by their sheer willpower.

#### Human Saves

They have no bonuses or penalties.

#### Human Classes

They can be any Class.

#### Human Gear

They are limited only by their Class.

<div class="page"/>

#### Human Special Feature - Manifestation Of Will Power

Human determination and sheer force of will can have a direct impact on the outcome of an adventure. It can help overcome what seem to be insurmountable odds. Human will manifests itself in the form of "*re-roll*" dice.

##### Re-Roll Dice

"*re-roll*" dice allow changing the roll of any dice, at any moment in the game, for any reason. However its influence is limited:

<center>Expending 1 <em>re-roll</em> dice only changes the outcome of a roll of <em>1d6</em>.</center>

For example if a save requires two dice, you can expend 1 *re-roll* dice to attempt to change either one of those two dice, but you must leave the other intact. In order to change both dice, you must expend 2 *re-roll* dice.

Humans start with a single *re-roll* dice, but gain an additional dice every two levels.

Once a *re-roll* dice dice has been expended, you can recover them in two ways:

* *resting*: recovers 1 spent *re-roll* dice.
* *leaving the dungeon*: returning to the surface recovers all spent dice.

<div class="page"/>

#### Human Special Feature - Mind Over Body

Humans can expend one of their *re-roll* dice to cure any status ailment.

#### Human Special Feature - Human Perseverance

When a human character's HP goes down to *0*, and they have remaining *re-roll* dice, they can expend one re-roll dice and recover *1d6* HP to keep going. They can choose to expend additional *re-roll* dice and recover additional *d6* HP during this process of recovery.

#### Human Special Feature - Human Intuition

When a human makes a save roll of *6*, they have a *+1* to saves of that nature until the encounter or event is over.

#### Human Special Feature - Inspiring Determination

When a human lands a *critical attack*, for the rest of round other characters add a *+1* to *(character_level)* die they roll.

<div class="page"/>

## Classes

### Fighter

<figure>
  <center><img src="../Images/fighter.png" height="400" alt="A fighter in plate armor."></center>
  <i><center><figcaption>A fighter can help keep monsters at bay.</figcaption></center></i>
</figure>

Fierce and resilient damage dealing combatants.

#### Fighter Gear

Fighters are able to equip any weapons and armors they find.

#### Fighter Boon - Enhanced Swordsmanship

When engaged in melee combat, Fighters can ignore one *d6* roll of *1* for calculating accuracy, see *attack accuracy*.

<div class="page"/>

#### Fighter Boon - Deadlier Combat

When landing a successful hit, they re-roll any damage die on *1*s.

#### Fighter Boon - Attack Frenzy

Upon defeating an enemy they can strike another target that same round (two attacks on that turn).

#### Fighter Boon - Battlefield Resilience

Fighters gain an additional *+3 HP* on *character_level* 1, and an additional *+1 HP* every odd level (3, 5, etc).

#### Fighter Boon - Overwhelming Blow

When engaged in melee combat, and landing a critical attack. If the target is a "regular sized" & "non-undead" humanoid, Fighters will overwhelm their opponent knocking them violently to the ground. The target remains stunned and inactive for one round.

<div class="page"/>

### Healer

Healers are casters focused on defensive magic. Healers start with two spell slots and gain an additional spell per level. As they level up, not only do they gain more spell slots, some spells also become more powerful (what matters is the Healer’s level not the specific slot used). Upon resting, Healers recover all their spell slots.

#### Healer Gear

Healers are able to use any armor they find, however they can't use 2 handed weapons.

#### Healer Boon - Innate Use Of Magic

Healers know all Healer spells from the start and can cast them from any slot at any given time.

#### Healer Boon - Party Focused Scroll Casting

Healers can use mage scrolls and wands, however they can only use scrolls that target their allies.

#### Healer Boon - Improved Mending

Healers heal *(1+character_level)* HP each time they use a bandage, and gain a +*(character_level)/2* bonus when using an antidote to neutralize poison.

Additionally, from level 2 onward healers heal an additional *+(character_level/2)d6* HP when using a Healing Potion.

#### Healer Boon - Enhanced Antibodies

Healers are immune to sickness and can't be afflicted by a diseased status.

#### Healer Boon - Potion Mixer

Healers can combine the positive attributes of two bottles into a single bottle, though they must roll a successful magic save each time.

#### Healer Boon - Expert Field Medic

Healers are the only ones who can freely use curative items on others in the middle of battle.

#### Healer Boon - Knowledge Of Anesthetics

Upon reaching level 3, a Healer has mastered sleeping potions and can use them as a localized anesthetic, relieving some of the burden of fatigue. A healer can use a sleeping potion to restore a fatigued slot *(character_level)* times.

<div class="page"/>

#### Healer Spell List

* **Heal party**: Restores *(character_level+1)d6/2* HP to all allies in a room.
* **Aura of light**: Allows the party to see in the dark for *((character_level)/2+1)* floors, providing illumination, additionally it grants the party +*(character_level/2+1)* AC vs evil.
* **Purify**: Neutralizes poison, heals sickness and reverses expiration to a character's items (all effects apply at once).
* **See hidden**: Adds a *+2* to party members search and trap disablement rolls, lasting for the traversal of *2*(character_level+1)* rooms. Revisited rooms count. Dispels when traversing a staircase.
* **Enhanced Alacrity**: Provides the party a *+1* to dex rolls and reduces miss die roll by one for one encounter (can be used for trap saves or other similar events). This special spell is done instantly and can be performed out of turn on request from a party member.

<div class="page"/>

### Mage

<figure>
  <center><img src="../Images/mage.png" height="400" alt="An experienced mage lost in thought."></center>
  <i><center><figcaption>Mages can help turn the tide of a battle.</figcaption></center></i>
</figure>

Mages are versatile casters capable of offensive and defensive magic. They start with two spell slots and gain an additional spell per level. As Mages level up, not only do they gain more spell slots, some of the spells in their possession also become more powerful. When casting, the slot used does not matter, what matters is the Mage’s level.

While extremely versatile and powerful, Mages require preparing ahead of time. They must first assign a known spell to a slot before it can be cast. Upon resting, Mages recover all their spells and can reassign known spells to their slots.

<div class="page"/>

#### Mage Gear

Mages are unable to use 2 handed weapons, and they can only equip Bringadines as armor.

#### Mage Boon - Universal Scroll Casting

Mages can use any scroll to cast a spell. However using a scroll consumes it.

Similarly, a Mage is able to use a wand if found.

#### Mage Boon - Magic Scholar

Mages can learn new spells from scrolls found in their adventures (unfortunately, the ones sold in the market are only good enough for casting not studying). They learn new spells when they bring a scroll of an unknown spell to the surface.

#### Mage Boon - Magical Attunement

Due to their mastery of magic, Mages can re-roll *magic save* die that land on one.

#### Mage Spell List

* **Invigorate**: Increases the party's melee & ranged combat output by +*character_level* for the rest of the battle.
  * Both Mages & Healers can read a scroll with this spell.

<div class="page"/>

* **Protection**: Increases the party's Armor Class by +*character_level* for the rest of the battle.
  * Both Mages & Healers can read a scroll with this spell.
* **Restore Vitality**: Target recovers *(character_level)d6* HP.
  * Both Mages & Healers can read a scroll with this spell.
* **Revive**: Resurrects a fallen character to *(1d6+character_level+1)* HP.
  * Unless the party is at a rest spot, it requires a magic save to succeed.
  * Scrolls of this spell are rare, and can only be found in special chests and sold by magical/special item vendors.
  * Both Mages & Healers can read a scroll with this spell.
* **Fireball**: Launches an exploding ball of fire damaging all susceptible monsters in the room by *((1+character_level)d6)/2+character_level*.
  * On a critical attack, susceptible monsters must roll a save or receive half damage for *(character_level+1-dungeon_level)* turns.
  * Half damage on monster save.
  * Only Mages can read a scroll with this spell.
* **Illuminate**: Can be used instead of torches to illuminate your surroundings.
  * Lasts for *(character_level)* dungeon levels, meaning the entire way in or the entire way out.
  * Dispels upon resting.
  * Only Mages can read a scroll with this spell.

<div class="page"/>

* **Invisibility**: Target is invisible for 3 rounds, meaning they get no damage from melee or ranged enemy attacks.
  * Rogues automatically perform sneak attacks when their target is susceptible.
  * Only Mages can read a scroll with this spell.
* **Stop**: Target remains immobilized for *(character_level-dungeon_level+1)* turns.
  * Only Mages can read a scroll with this spell.
* **Bora Burst**: Cold wind swirl bursts violently causing *(character_level+1)* cold damage to *(character_level+1)* susceptible monsters.
  * The cold brings great discomfort to all susceptible monsters in the room, decreasing monster save rolls by *-1* for the rest of the encounter; this penalty applies to the saves for this spell mentioned below.
  * On critical, afflicted monsters must roll a monster save or remain motionless for *(character_level+1-dungeon_level)* rounds.
  * Half damage on monster save.
  * Only Mages can read scroll with this spell.

<div class="page"/>

### Paladin

<figure>
  <center><img src="../Images/paladin.png" height="300" alt="A fully armored paladin stands alert."></center>
  <i><center><figcaption>Paladins bring the might of their faith to the service of the party.</figcaption></center></i>
</figure>

*Paladins* are warriors whose might is directly related to their faith and piety. They are at their best when properly equipped and engaged in hand to hand combat. While they lack the tactical expertise of other combatants such as *Fighters*, they make up for this with strength gained through the might of their faith.

#### Paladin Gear

*Paladins* are capable combatants trained to use all sorts of armor and weapons they find. However, not all abilities will be available to them unless they are equipped with a helmet, plate armor and wield either a single or two handed weapon.

<div class="page"/>

Because of this, *Brownies* are discouraged from taking this Class given their limitations that make permanently unable from benefiting from some of this class's boons.

#### Paladin Boon - Resistant to Evil

*Paladins* are shielded from undead and any purely evil compulsion. Any attempt to manipulate a *Paladin*'s mind by them will be piously yet severely punished.

#### Paladin Boon - Holy Aura

*Paladins* boost morale and defenses due to the influence of their holy aura, gaining and providing everyone in the party with a *+1* on any rolls against mental compulsion and resisting disease regardless of the type of adversary.

#### Paladin Boon - Armor of Purity

*Paladins* who are properly equipped with a melee weapon, full plate and helmet get and provide additional defensive bonuses.

*Paladins* gain:

* A +*character_level* AC bonus, regardless of the nature of the opponent.
* +*(1+character_level/2)* bonus to save rolls when fighting *undead* or inherently *evil* monsters.

<div class="page"/>

Additionally, they provide the party:

* A +*(1+character_level/3)* AC bonus against purely evil and undead opponents.

To clarify, all their equipment requirements must be met for this boon to apply. If the *Paladin* lacks a weapon, or is using a ranged weapon, or **any** part of their armor is lacking then they loose all benefits in this boon.

#### Paladin Boon - Channel Divine Favor

A *Paladin* equipped with a single or two handed weapon can channel divine favor by means of prayer. *Paladins* can make use of this boon *character_level* times, recovering one per rest and all upon leaving the Dungeon.

These boons are:

* *Blessing*: Provides a *+1* to a fellow party member's saving throw. This boon can be applied during someone else's turn, but it MUST be applied before rolling dice, otherwise it's too late and it has no effect.
* *Center Mind*: This boon can free a teammate from the effects of compulsion leaving no secondary/after effects, effectively neutralizing that compulsion attack.
* *Purify*: A *Paladin* rolls one *d6*, on a roll of *(4+dungeon_level-character_level)* a character is cleared of poison or disease (just one). *poisoned_level* has no effect on these calculations.
* *Sacred Healing*: A *Paladin* can pray for recovery, restoring +*(character_level)* HP to a party member. However if this party member consumes a healing potion instead it recovers *(character_level/2+1)d6* HP as the contents of the bottle are now blessed. To do this, the boon must be applied during that character's turn and the character must choose to drink a potion as its action.
* *Armor Of Faith*: One of your party members is afforded sacred protection for *character_level* rounds of +*(1+character_level/2)* AC and +*(1+character_level/2)* to saves. This can only be used during battle, and only on the *Paladin*'s turn, causing the *Paladins* to lose that round, and spend the next one in prayer.
* *Cleansing Light*: The *Paladin* unleashes a purifying wave of light that inflicts *(character_level)d6* Damage to any evil or hostile undead nearby (no save). However, this attack comes at a steep cost as the *Paladin* endures a tremendous sacrifice to purify its surroundings causing *(1+character_level/2)* damage.

If a *Paladin* activates one of these boons during battle then it must spend its next turn in prayer - the *Paladin* will not be able to perform any action. The benefits remain even if the *Paladin* is slain.

In Order To Channel Divine Favor A *Paladin* MUST be equipped with a single or two handed melee weapon, as they use their weapon as a means to channel divine energy.

<div class="page"/>

#### Paladin Boon - Purity Of Body

*Paladins* are immune to disease.

#### Paladin Boon - Radiant Health

*Healers* gain *(character_level+1)/2* healing with any item or spell they use. This benefit does not extend to any other class.

#### Paladin Boon - Call For Battle

Melee combatants gain *(character_level+1)/2* to damage.

#### Paladin Boon - Preserve Good

They are extremely vulnerable to attack by anything holy or divine as they are close to forbidden to raise arms against them. All their collective boons against undead and evil gain a negative value. And roll against *2* instead of *1* for miss die calculation purposes.

If their boons make their total AC negative, they will incur AC damage each round.

#### Paladin Boon - Rigid Resilience

*Paladins* training grants them extraordinary resilience, however this comes at the cost of a modicum of dexterity. They have a *+1* penalty to *dex Saves*, and gain a *-1* boon to *Body Saves*. However to their unique phisiology and upbringing, Dwarfs are unaffected by this boon their saves are untouched.

<div class="page"/>

#### Paladin Boon - Inflexible Diplomacy

*Paladins* are very strict when it comes to social interactions. They are unwilling to have any kind of diplomatic relations with certain classes of monsters:

* *Undead*: *Paladins* are irritated by their aura and will attack undead on the spot. Any friendly undead will steer clear of your party.
* *Fiends*: A *Paladin* will never talk to or capture a fiend, but attempt to slay them instead. Even when a fiend is helpless, to a Paladin they are abominations and their existence is a menace in itself.

Additionally, *Paladins* shun bribery choosing to intimidate instead. This uncharitable righteousness makes it hard for them to relate with certain monsters:

* *Orcs*: Orcs will only be willing to ignore a party on a roll of *6* regardless of who does the talking. However Orcs being fearless means that as long as a *Paladin* does the talking, they will neither provide clues nor assistance.
* *Goblins*: Goblins are easily frightened and will only be friendly on a roll of *6* regardless of who does the talking. However they are cowardly enough to be subdued into revealing clues.

<div class="page"/>

#### Paladin Boon - Self Sacrifice

A *Paladin* can absorb half of the damage inflicted to a party member from a trap or event, and once per battle from an enemy.

### Ranger

Rangers are versatile explorers who combine combat effectiveness, basic healing knowledge and exploration skills. Being more of a generalist that provides support on many fronts to its more specialized teammates.

<figure>
  <center><img src="../Images/ranger.png" height="300" alt="A well equipped Ranger eager to explore new depths."></center>
  <i><center><figcaption>Rangers are versatile explorers who have a wide range of skills.</figcaption></center></i>
</figure>

#### Ranger Gear

Rangers are able to use anything they find except for plate armor.

#### Ranger Boon - Adept Explorer

Rangers gain a *+1* to rolls when searching and disabling traps.

#### Ranger Boon - Situational Awareness

Due to their profound bodily awareness and their keen attention to their surroundings, Rangers can re-roll *dex save* dies that land on one.

#### Ranger Boon - Expert Marksmanship

Rangers have two handed weapon accuracy when wielding a bow.

#### Ranger Boon - Bow mastery

When a Ranger is equipped with a ranged weapon, and lands a critical attack. They fire an additional arrow, potentially triggering a chain of attacks.

#### Ranger Boon - Ambidextrous

When wielding two single handed weapons, Rangers have two-handed weapon accuracy. Additionally, when landing a critical attack, rangers use their second weapon to make an additional strike to an adjacent adversary.

#### Ranger Boon - Basic Medical Knowledge

Rangers can use healing potions more effectively, healing an additional *+(character_level/2)* HP.

<div class="page"/>

#### Ranger Boon - Basic field medic training

Rangers can use cure potions on others during combat, but must perform a successful *Dex Save* to do this.

#### Ranger Boon - Antivenom Treatment

Rangers can add half their level for the purposes of antidote rolls. Regardless of the discrepancy, a ranger is always able to cure poison on a roll of *6*.

#### Ranger Boon - Animal Empathy

Rangers can avoid fighting animals that are friendly (but can't persuade them). Brownie rangers gain a *+1* to any persuadable animal reactions.

#### Ranger Boon - Ranger Reconnaissance

Rangers always peer into the room they're entering, looking for signs of trouble. Hence when a Ranger is the first in the room, Monsters have a tougher time catching them unprepared for combat.

<div class="page"/>

### Rogue

<figure>
  <center><img src="../Images/brownie_rogue.png" height="400" alt="A crafty looking brownie rogue."></center>
  <i><center><figcaption>Rogues can help circumvent some of the deadly perils of your journey.</figcaption></center></i>
</figure>

Rogues are equally dexterous and deadly. They bring an equally valuable set of skills to weapon combat and to exploration.

<div class="page"/>

#### Rogue Gear

Rogues are able to use anything they find except for plate armor.

#### Rogue Boon - Expert Explorer

Rogues get a *+1* to search and lock picking rolls. Additionally they get a *+2* to trap rolls.

#### Rogue Boon - Sneak Attack

Rogues deliver devastating sneak attacks to susceptible enemies (enemies such as undead may be immune, receiving a normal attack instead). To inflict them they must first hide, by spending a turn inactive and succeeding a dex save, then they produce a *(6\*character_level)d6* damage. Basically they gain full damage die plus an additional *1d6* roll of damage.

#### Rogue Boon - Deadly Sniper

When equipped with a ranged weapon, Rogues get a *+1* to their dex save when rolling for sneak attacking.

<div class="page"/>

#### Rogue Boon - Magical Item Use

Starting at level 2, Rogues are able to use scrolls or wands with a proficiency of 1/2 their *character_level*. Though to use one, they must cast a successful *magic save*.

Revive scrolls require 2 consecutive successful *magic saves* to succeed.

#### Rogue Boon - Rogue Reconnaissance

Rogues always peer into the room they're entering, looking for signs of trouble. Hence when a Rogue is the first in the room, Monsters have a tougher time catching them unprepared for combat.

#### Rogue Boon - Finishing Blow

On a critical attack Rogues can deliver a deadly blow capable of finishing an opponent on a single strike. When landing a critical attack, roll against *(monster_hp_dice - character_level)*, if the attack succeeds, you have defeated your opponent. If it fails, it will still inflict normal damage.

This attack does not affect bosses.
