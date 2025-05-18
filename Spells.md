**As of Version 1.3.11**

# Bubble

Casting Bubble will place the user into a floating, slippery bubble that makes it rather difficult to navigate. Shooting Bubble will instead place any hit mob or player into the soap bubble. Players can attempt to break free by sneaking repeatedly.

Mana usage does not scale.

## Modifications

Focus:
	Increases duration of bubble. Caps out at 13.5x time (+1250%, 52 minutes 40 seconds), with 154 trait.
	-Note, mislabeled in 1.3.11

Power:
	Increases the 'soapiness' of the bubble. 1 trait corresponds to 2 soapiness. No maximum.
	Soapiness affects how many times a player must sneak in order to escape; one sneak for each soapiness.
	Negative trait will cause the bubble to become visually distorted, but will always result in the bubble breaking after a single sneak.
	-Note the lack of a maximum means that it can be made quite torturous for other players.

## Other notes

Mobs will not try to escape the bubble. This will not stop them from shooting, however.
The more times a player attempts to escape the bubble, the larger it will become. This can result in very large bubbles, if there is a large amount of soapiness.
Casters can still escape via dispell magic, even if the bubble has very large soapiness.

# Catapult

The Catapult spell will always be shot, regardless if 'shooting' or 'casting' the spell. If the spell hits a block, it will transform into an entitiy, similar to falling sand, that is flung into the air. If this block falls onto a mob, it will also deal a very inconsistent amount of damage to the mob.
If the spell hits a mob, it will launch the mob a small distance into the air and apply slow falling on them. Hitting the mob again mid air will instead fling them away.

Mana usage does not scale.

## Modifications

Air:
	Increases the slow fall duration when hitting mobs. Caps out at 5x time (+400%, 12 seconds), with 10 trait.

Focus:
	Causes Shulker levitation on affected mobs, for 10 seconds. This outlasts the slowfall, and so can be used to deal fall damage to mobs.
	Blocks hit will instead never fall back down. Any amount toggles, does not scale with trait.

Harmony:
	Greater than 0 trait, but less than or equal to 10, will cause the spell to only affectt mobs. Greater than 10 trait will cause the spell to only affect blocks.

Power: 
	Increases pushing power when comboing mobs (the second hit, when they are mid air). Caps out at 2x pushing power, with 10 trait. Unaffected by negative trait.

Strength:
	Increases initial launch speed, when hitting both mobs and blocks. Caps out at 5.1, with 70 trait.
	-Note, this does not correspond to 5 times the distance that targets are launched; it is **speed**. This results in **significantly** more than 5x the height.
		Combining with focus trait (levitation) will cause blocks to get stuck around 260 blocks in the air. However, the levitation's set speed will signifcantly reduce the height that mobs are sent.

## Other notes

Testing the damage of Catapult's falling blocks on a warden showed as little as 10 damage [5 hearts] and up to 110 damage [55 hearts]. Most hits were around ~20 damage [10 hearts]. What the block is does not matter. This means it can be extremely dangerous to catapult blocks above the user, as they may be one-shot, even by seemingly innocuous blocks like leaves.
Because this spell turns blocks into entities, it is possible to then pickup the entity-block if it falls on a torch or similar object. This can be used to pick up blocks that would be otherwise unobtainable, however some blocks are blacklisted from this (as of 1.1.0, bedrock and similar blocks cannot be picked up like this).
Using catapult on a block that has another block directly above it can cause it to become stuck as an entity, as if the focus modification was applied. To get rid of these, simply hit the entity-block from above with catapult - Once it comes into contact with the ground again, it will either place or drop as an item.
Despite casting and shooting having the same functionality, using the 'shoot' action has a shorter cooldown.

# Flame

The Flame spell will place a glyph with a range of 3-4 that transmutes various blocks; burning grass into dirt, igniting logs and leaves, melting obsidian into lava. If there are no nearby mobs or players, it will then immediately disappear.
If there are mobs or players within range, the spell will repeatedly set them on fire, as well as ignite nearby netherack and transmute covered sand into glass. 
Shooting the spell will make the glyph appear somewhat in front of the caster, but it will always immediately disappear.

Mana usage is not scaled.

## Modifications

Power:
	Increases range. Caps out at 32 radius, with 28 trait. Each trait is another block of radius. Negative trait reduces the radius, capping at 0.
	-Note the area of this spell scales quite quickly, and can become **very** laggy when at a large size.

## Other notes

Can be quite laggy if a lot of mobs or players are affected.
Fire-immune mobs or players (i.e. kirin) will produce a lot of particles when affected by the spell, but will not take damage.

# Protection

The Protection spell will create a shield bubble roughly 1.5 blocks in radius around the caster. This bubble is not hard, but rather simply exerts a force on all mobs and non-user projectiles that enter it. Because of this, a small shield (such as the default one) may still permit fast moving projectiles (including arrows) to hit the user. 

Mana usage is scaled by the number of mobs/projectiles being pushed.

## Modifications

Blood:
	Permits hostile mobs into the shield. Any amount toggles.

Generosity:
	Causes the shield to be placed at the caster's location with a glyph, rather than following the caster. Does not function when shooting the spell. Any amount toggles.
	-Note, placed shields still consume the caster's mana when pushing things, and may fail if the caster has insufficent mana. Additonally, placing a shield glyph will dispell any currently around the player, though there is no limit on placed shields.

Ice:
	Permits players into the shield. Any amount toggles.

Life:
	Permits passive mobs into the shield. Any amount toggles.

Power:
	Increases shield size. Every 4 trait corresponds to roughly 1.5 blocks radius, when not sneaking. Negative trait will reduce size, capping at 0.

## Other notes

Sneaking will cause the bubble to double in size.
Only one shield bubble can be around the player at a time (as of 1.3.7).

# Scorch

The Scorch spell is primairly used as an ingrediant for more useful spells. Casting it will place the spell glyph into the world, where it will turn any grass or dirt it is placed directly on into coarse dirt. Shooting Scorch will not have any effect (the glyph mometairly appears, but disappears without acomplishing anything.).

Mana usage is not scaled.

## Modifications

Power:
	Increases range. Alegedly; does not actually increase the distance at which grass/dirt is turned to coarse dirt.

## Other notes

Despite the spellbooks description, adding fire trait will not make scorch more powerful; it will instead transform it into the more useful 'flame' spell.