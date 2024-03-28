**Current to Version: 1.2.0**

# Bangle of Comradery

The Bangle of Comradery is a simple strap that can be worn by players in either of their wrists. They can be dyed different colours, or made to glow by adding glowstone dust.

To unicorns, however, they become more than a fashionable accessory! Unicorns can "sign" a bangle by using (right-clicking) with the item in their main hand. Once signed, they can then give out the bangle to other players to wear.

When wearing a signed bangle, that player will be considered an "ally" by any spells cast by the player that signed. Allies of a unicorn are given special considerations, such as being allowed inside of their shield, receiving resources from spells that redistribute health.

Unicorns can also take their allies with them using their group teleport ability.

## Obtaining

1. Crafting

<div align="center">

| ![S][string] | ![L][leather] | ![S][string] |    |   |
| - | - | - | -- | - |
| ![L][leather] |   | ![L][leather] | ![->][crafting_arrow] | ![Bangle of Comradery][friendship_bracelet] |
| ![S][string] | ![L][leather] | ![S][string] |    |   |

</div>

2. Glowing

<div align="center">

| ![Bangle of Comradery][friendship_bracelet] | ![G][glowstone_dust]  | <img width="16px" /> |   |   |
| - | - | - | -- | - |
|   |   |   | ![->][crafting_arrow] | !["Bangle of Comradery (Glowing)"](https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/friendship_bracelet.png "Bangle of Comradery (Glowing)") |
| <img height="16px" /> |   |   |   |   |

</div>

[glowstone_dust]: images/item/glowstone_dust.png "Glowstone Dust"
[leather]: images/item/leather.png "Leather"
[string]: images/item/string.png "string"
[friendship_bracelet]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/friendship_bracelet.png "Bangle of Comradery"

# Crystal Heart

The Crystal Heart is a large, magically-enfused crystal in the shape of a giant heart. It's mainly associated with the crystal empire and when activated has the ability to serve as a support item, like a beacon, which provides healing to nearby players who need it.

## Obtaining

1. Crafting

The crystal heart has to be crafted by placing [crystal shards](Materials#Crystal-Shard) in a heart-shape in the crafting table.

<div align="center">

| ![Crystal Shard][crystal_shard] |    | ![Crystal Shard][crystal_shard] |   |   |
| - | - | - | -- | - |
| ![Crystal Shard][crystal_shard] | ![Crystal Shard][crystal_shard] | ![Crystal Shard][crystal_shard] | ![->][crafting_arrow] | ![Crystal Heart][crystal_heart] |
|   | ![Crystal Shard][crystal_shard] |   |   |   |

</div>

## Usage

The crystal heart can be placed down by right-clicking with it on any solid supporting block however, much like the beacon block, its abilities will only activate if it is placed in a specially crafted altar constructed out of other crystal-like blocks.

Once activated, the crystal heart will begin distributing health between the entities within its range, pulling from hostile mobs in order to heal players and allies that are in need.

The Crystal Heart will consider all of the following as allies to the player:
- Horse and Ping (when saddled)
- Cat, Wolf, and Parrot (when tamed)
- Creeper (when tamed by an earth pony)
- Villagers, Wandering Traders

In terms of mods, it will also consider any entities that match the following criteria:
- anything that has the ability to be saddled (implements Saddleable or extends one of the above)
- anything that can be samed (extends TameableEntity or one of the above)
- anything that is a merchant (extends MarchantEntity

Note that health is distributed **equally** between all target entities within range, so the more you have the less effective the heart will be without getting more hostile mobs to balance the supply. Mobs at full health are not counted towards the demand.

### Altar Construction

<img align="right" src="https://github.com/Sollace/Unicopia/assets/6429283/f6d4f0d1-6073-4c3a-a1f0-c88951cb3881" width="30%" />

The crystal heart's altar functions as a reconstruction of the stand used to support the heart in the Crystal Empire. Without it, the heart is unable to function.

The altar is made out of three parts:

1. The bottom pyramid
2. The top pyramid
3. The heart itself

Each pyramid is made out of the base block materials. There isn't a lot of restrictions on what types of blocks, so long as they meet the category requirements (see table) and that they form a square pyramid with 2 layers, and an end rod as a tip.

You have to create two of these pyramids, on pointing up and one pointing down, with a single block gap between the end rods in the middle. Once you have those, you can then place the crystal heart in the middle to activate it.

As of 1.2.0, the Crystal Heart's altar accepts any blocks from the `unicopia:crystal_heart_base` and `unicopia:crystal_heart_ornament` tags as part of its contruction.

#### Crystal Heart Base

<div align="center">

| Block Tag | Block Name |
| --------- | ---------- |
| `unicopia:crystal_heart_base` | <ul><li>minecraft:diamond_block</li><li>minecraft:quartz_block</li><li>minecraft:quartz_bricks</li><li>minecraft:quartz_slab</li><li>minecraft:quartz_stairs</li><li>minecraft:quartz_pillar</li><li>minecraft:smooth_quartz</li><li>minecraft:smooth_quartz_slab</li><li>minecraft:smooth_quartz_stairs</li><li>minecraft:chiseled_quartz_block</li><li>minecraft:amethyst_block</li><li>minecraft:netherite_block</li><li>minecraft:emerald_block</li></ul> |
| `unicopia:crystal_heart_ornament` | <ul><li>minecraft:end_rod</li></ul> |

</div>

### Defending Your Heart

The crystal heart is the natural enemy of all hostile mobs, so once you've placed it down you have to be prepared to defend it. Any mobs in the vicinity will attempt to reach and destroy the crystal heart at all costs. If any zombies reach the altar, they will slowly damage the crystal heart until it eventually breaks turning back into shards.

If you're able to successfully fend of enemies, damaged crystal hearts will slowly regenerate their health and reward the player by healing them with health taken from your enemies.

[crystal_shard]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/crystal_shard.png "Crystal Shard"
[crystal_heart]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/crystal_heart.png "Crystal Heart"


# Wings of Icarus

The Wings of Icarus were an early attempt by the unicorn tribe to try and give themselves the same abilities as the pegasi.

## Using

They are a magical amulet that when worn, creates a projection of magical wings on the wearer., which grants them the ability to fly like a pegasus for limited time. It has a set duration and charge, and the physical form of the amulet degrades over time so one has to be cautious when using it.

When the amulet is close to running out of energy or is in the process of breaking, it wil emit a warning sound to the wearer to indicate that they have to find ground. If the wearer fails to do so, the amulet may break and become ineffective.

Once an amulet has exhausted its energy supply the only way to recharge it is, as a Unicorn, it refill it with their mana by right-clicking.
As a non-unicorn, other tribes without magical abilities need to find [another way](#Grogars-bell) to get the energy they need.

## Obtaining

1. Crafting

   To craft this amulet, you need to first find a [gemstone](Materials#Gemstone) and two [golden wings](Materials#Golden-Wing) crafted from [golden feathers](Materials#Golden-Feather).

   Crafting all three together in a crafting table will yield one Wings of Icarus with an initial half charge.

   <table>
   <tr><td>

   | ![Golden Nugget][gold_nugget] | ![Golden Nugget][gold_nugget] | ![Golden Nugget][gold_nugget] |   |   |
   | - | - | - | - | - |
   | ![Golden Nugget][gold_nugget] | ![Pegasus Feather][pegasus_feather] | ![Golden Nugget][gold_nugget] | ![->][crafting_arrow] | ![Golden Feather][golden_feather] |
   | ![Golden Nugget][gold_nugget] | ![Golden Nugget][gold_nugget] | ![Golden Nugget][gold_nugget] |   |   |

   </td><td>

   | ![Golden Feather][golden_feather] | ![Golden Feather][golden_feather] | ![Golden Feather][golden_feather] |   |   |
   | - | - | - | - | - |
   | ![Golden Feather][golden_feather] | ![Gemstone][gemstone] | ![Golden Feather][golden_feather] | ![->][crafting_arrow] | ![Golden Wing][golden_wing] |
   | ![Golden Feather][golden_feather] | ![Golden Feather][golden_feather] | ![Golden Feather][golden_feather] |   |   |

   </td><td>

   |   | <img height="16" /> |   |   |   |
   | - | - | - | - | - |
   | ![Golden Wing][golden_wing] | ![Gemstone][gemstone] | ![Golden Wing][golden_wing] | ![->][crafting_arrow] | ![Wings of Icarus][pegasus_amulet] |
   | <img height="16" /> |   |   |   |   |

   </td></tr>
   </table>

[pegasus_feather]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/pegasus_feather.png "Pegasus or Gryphon Feather"
[gold_nugget]: images/item/gold_nugget.png "Golden Nugget"
[golden_feather]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/golden_feather.png "Golden Feather"
[golden_wing]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/golden_wing.png "Golden Wing"
[gemstone]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/gemstone.png "Gemstone"
[pegasus_amulet]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/pegasus_amulet.png "Wings of Icarus"
[gemstone]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/item/gemstone.png "Gemstone"

# Dragon Breath Scroll

The Dragon Breath Scroll is an item for long-distance communication. It allow you to send items to a specific player or nametagged entity instantly no matter how far they are away.

## Using

To use the scroll, you first need to rename the item in an anvil with the name of whoever you want to send the item two. Once you've done that, you just have to right-click with the scroll in your main hand to send whatever is in your offhand to the recipient. After a short while the item will appear near the player/entity in burst of flames.

Some items have special actions when sent through the dragon breath scroll.

i.e. Sending an anvil to a player will drop it on their head.

# Grogar's Bell

Grogar's Bell is an artefact found occassionally in mineshaft chests and abandoned cities underground.

## Using

The bell can be charged with magic by right-clicking mobs to drain their energy, which will leave them innert whilst filling the bell.

Once a bell has been filled, the player can right-click with the bell in their hand again to use it on themselves to refill their own mana, or to recharge the Wings of Icarus.

## Interactions

The bell has direct interactions with the alicorn amulet. If both are stored in the same location, the alicorn amulet may drain mana from the bell.

# Meadowbrook's Staff

Meadowbrook's Staff is a large stick. You can smack things with it.

It's also useful for getting around restrictions on opening and closing [Crystal Doors]](Crystal-Door)

# Spellbook

# Alicorn Amulet

# Unicorn Amulet

## Obtaining

### Altar Construction

### King Sombra

### Repairing

[crafting_arrow]: images/recipe_grid/crafting_arrow.png "Crafting"