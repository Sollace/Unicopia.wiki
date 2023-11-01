## Spell Traits

Spell traits form the basis of the [magic system](Magic-&-Spell-Casting) in Unicopia and are primarily used to craft different spells as well as customise their behaviours.

Traits belong to different groups, which affects their alignment (how much corruption) the player receives when using spells with those traits.

| Group     | Corruption Change | Traits |
| --------: | :---------------- | :----- |
| Natural   | -0.2              | ![strength] Strength<br>![focus] Focus<br>![knowledge] Knowledge<br>![life] Life |
| Darkness  | +0.4              | ![darkness] Darkness<br>![rot] Rot<br>![famine] Famine<br>![poison] Poison<br>![blood] Blood |
| Elemental | -0.02             | ![power] Power<br>![earth] Earth<br>![fire] Fire<br>![ice] Ice<br>![water] Water<br>![air] Air |
| Magical   | -0.1              | ![order] Order<br>![chaos] Chaos<br>![kindness] Kindness<br>![happiness] Happiness<br>![generosity] Generosity |

## All Item Traits

<details>
<summary>Unicopia's Items</summary>

### Unicopia's Items

| Item ID(s)                    | Traits                                       | Item ID(s)                                                                         | Traits                             |
| ----------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------- |
|  `unicopia:from_the_sky`      |                                              |  `unicopia:organic_plant_derived`                                                  |
| Pegasus Feather               | ![life] x1 ![air] x9 ![kindness] x10         | Zap Leaves<br>Zap Log<br>Stripped Zap Log<br>Zap Wood<br>Stripped Zap Wood<br>     | ![earth] x2 ![life] x1 ![chaos] x3 |
| Gryphon Feather               | ![life] x1 ![air] x9 ![kindness] -x6         | Granny Smith Apple Leaves<br>Sweet Apple Acre Leaves<br>Sour Apple Leaves<br>Mango | ![earth] x2 ![life] x1             |
| `unicopia:uplifting_trinkets` |                                              | `unicopia:special`                                                                 |
| Music Disc (Crusade)          | ![order] x10 ![happiness] x9                 | Empty Jar                                                                          | ![air] x9                          |
| Music Disc (Pet)              | ![order] x10 ![kindness] x8 ![focus] x9      | Cloud in a Jar                                                                     | ![air] x8 ![water] x6              |
| Music Disc (Popular)          | ![order] x10 ![generosity] x8 ![focus] x9    | Storm in a Jar                                                                     | ![air] x8 ![water] x6 ![power] x9  |
| Music Disc (Funk)             | ![chaos] -x10                                | Lightning in a Jar                                                                 | ![air] x8 ![water] x6 ![power] x9  |
| Bangle of Comradery           | ![generosity] x1 ![order] x2 ![happiness] x1 | Zap Apple Jam Jar                                                                  | ![air] x8 ![chaos] x6              |
| `unicopia:edible_plant_based` |                                              | Mug                                                                                | ![earth] x1 ![order] x1            |
| Granny Smith Apple            | ![life] x3                                   | Golden Feather                                                                     | ![order] x16 ![chaos] -x14         |
| Sweet Apple Acres Apple       | ![life] x3                                   | Butterfly                                                                          | ![darkness] x4 ![blood] x7         |
| Sour Apple                    | ![life] x3                                   | Spellbook                                                                          | ![power] x18 ![darkness] x7        |
| Zap Apple                     | ![chaos] x5                                  | Wings of Icarus                                                                    | ![power] x18 ![order] x10 ![power] x9 |
| Rotten Apple                  | ![rot] x2                                    | Alicorn Amulet                                                                     | ![strength] x23 ![order] -x10 ![power] x11 ![darkness] x2 |
| Cooked Zap Apple              | ![chaos] x10                                 | `unicopia:from_the_ground`                                                         |
| Daffodile Daisy Sandwich      | ![life] x2 ![earth] x1                       | Crystal Heart                                                                      | ![order] x19 ![power] x17          |
| Hay Burger                    | ![life] x2 ![earth] x1                       | Crystal Shard                                                                      | ![order] x2 ![power] x6            |
| Hay Fries                     | ![life] x1 ![earth] x2                       | Gemstone                                                                           | ![order] x1 ![power] -x1           |
| Wheat Worms                   | ![life] x4 ![earth] x6                       | Pebbles                                                                            | ![earth] x3                        |
| Cider                         | ![chaos] x1 ![darkness] x1                   | Rock                                                                               | ![earth] x6                        |
| Juice                         | ![chaos] -x1 ![darkness] -x9                 | Weird Rock                                                                         | ![earth] x16 ![chaos] x9           |
| Burned Juice                  | ![chaos] -x1 ![darkness] -x19                | Rock Stew                                                                          | ![earth] x9 ![chaos] x16           |

</details>

### Vanilla Items

<details>
<summary>Overworld items</summary>

#### Overworld Items

| Item ID(s)                    | Traits                                       |
| ----------------------------- | -------------------------------------------- |
| `minecraft:items/overworld/banners` |
| Banner (all colours)          | ![order] x1 ![knowledge] x4 ![happiness] x1  |
| `minecraft:items/overworld/chaotic` |
| Gunpowder<br>Bow<br>Tnt Minecart    | ![chaos] x5 |
| `minecraft:items/overworld/clothing_bloody` |
| Saddle<br>Leather Helmet<br>Leather Chestplate<br>Leather Leggings<br>Leather Boots<br>Leather Horse Armor | ![blood] x1 ![strength] x5 |
| `minecraft:items/overworld/clothing_selfish` |
| Diamond Helmet<br>Diamond Chestplate<br>Diamond Leggings<br>Diamond Boots<br>Diamond Horse Armor<br>Golden helmet<br>Golden Chestplate<br>Golden Leggings<br>Golden Boots<br>Golden Horse Armor | ![strength] x10 ![earth] x0.5 ![generosity] -x1 |
| `minecraft:items/overworld/clothing_weak` |
| Chainmail Helmet<br>Chainmail Chestplate<br>Chainmail Leggings<br>Chainmail Boots | ![strength] x3 |
| `minectaft:items/overworld/clothing` |
| Iron Helmet<br>Iron Chestplate<br>Iron Leggings<br>Iron Boots<br>Iron Horse Armor | ![strength] x3 ![earth] x0.5 |
| `minecraft:items/overworld/edible_cooked_meat` |
| Cooked Chicken<br>Cooked Beef<br>Fermented Spider Eye<br>Cooked Mutton<br>Cooked Cod<br>Cooked Salmon<br>Cooked Porkchop<br>Cooked Rabbit<br>Rabbit Stew | ![famine] -x0.5 ![life] -x1 ![knowledge] x2 |
| `minecraft:items/overworld/edible_plant_based_and_modified` |
| Golden Apple<br>Encanted Golden Apple<br>Golden Carrot<br>Honey Bottle | ![order] x9 ![happiness] x10 ![strength] x7 ![focus] x14 |
| `minecraft:items/overworld/edible_plant_based` |
| Apple | ![life] x3 |
| Bread | ![earth] x3 ![kindness] x1 |
| Carrot on a Stick | ![chaos] x1 |
| Mushroom Stew | ![order] x2 ![life] x1 |
| Chorus Fruit | ![chaos] x2 |
| Popped Chorus Fruit | ![chaos] x3 |
| Beetroot | ![strength] x1 ![earth] x1 |
| Pumpkin Pie | ![happiness] x2 |
| Dried Kelp | ![life] -x1 ![rot] x0.03 |
| Beetroot Soup | ![earth] x1 |
| Suspicious Stew | ![chaos] x3  ![happiness] -x1 |
| Baked Potato | ![earth] x2 |
| Poisonous Potato | ![earth] x2 ![poison] x1 |
| Melon Slice | ![life] x1 |
| Cookie | ![happiness] x6 |
| `minecraft:items/overworld/edible_raw_meat_from_sea` |
| Cod<br>Salmon<br>Tropical Fish | ![life] x1 ![famine] -x2 ![water] x5 |
| `minecraft:items/overworld/edible_raw_meat_poisoned` |
| Spider Eye<br>Rotten Flesh | ![blood] x1 ![famine] x2 ![poison] x4 |
| `minecraft:items/overworld/edible_raw_meat` |
| Beef<br>Rabbit<br>Porkchop<br>Chicken<br>Mutton | ![blood] x1 ![famine] -x2 |
| `minecraft:items/overworld/from_the_ground` |
| Brick<br>Clay Ball<br>Prismarine Shard<br>Prismarine Crystals | ![earth] x4 |
| `minecraft:items/overworld/from_the_sky_with_kindness` |
| Feather | ![kindness] x8 ![air] x9 |
| `minecraft:items/overworld/from_the_sky` |
| Scute<br>Arrow<br>Fishing Rod<br>End Crystal<br>Spectral Arrow<br>Tipped Arrow<br>Splash Potion<br>Dragon Breath<br>Lingering potion<br>Phantom Membrane | ![air] x4 |
| `minecraft:items/overworld/full_o_death` |
| Pufferfish<br>Bone<br>Rabbit Foot<br>Shulker Shell<br>Leather | ![blood] x5 ![darkness] x9 ![rod] x1 |
| `minecraft:items/overworld/full_o_flame_from_ground` |
| Flint<br>Flint and Steel<br>Coal | ![fire] x3 ![earth] x2 |
| `minecraft:items/overworld/full_o_flame_from_organic` |
| Charcoal | ![fire] x2 ![earth] x3 |
| `minecraft:items/overworld/full_o_flame` |
| Fire Charge<br>Lava Bucket<br>Blaze Powder<br>Magma Cream<br>Glistering Melon Slice<br>Furnace Minecart | ![fire] x5 |
| `minecraft:items/overworld/full_o_ice` |
| Powder Snow Bucket<br>Snowball | ![water] x6 ![ice] x3 |
| `minecraft:items/overworld/full_o_life_wet` |
| Milk Bucket<br>Pufferfish Bucket<br>Salmon Bucket<br>Cod Bucket<br>Tropical Fish Bucket<br>Axolotl Bucket | ![water] x5 ![life] x5 |
| `minecraft:items/overworld/full_o_life` |
| Pumpkin Seeds<br>Bettroot Seeds<br>Melon Seeds<br>Cocoa Beans<br>Egg<br>Wheat Seeds<br>Wheat<br>Bone Meal<br>Honeycomb | ![life] x10 ![earth] x2 |
| `minecraft:items/overworld/full_o_water` |
| Water Bucket | ![water] x7 |
| `minecraft:items/overworld/intellectual_objects_enchanted` |
| Experience Bottle<br>Firework Rocket<br>Firework Star<br>Enchanted Book | ![knowledge] x9 ![order] x5 ![focus] x8 ![power] x2 |
| `minecraft:items/overworld/intellectual_objects_focused` |
| Potion<br>Glass Bottle<br>Eye of Ender | ![knowledge] x9 ![focus] x9 |
| `minecraft:items/overworld/intellectual_objects_ordered` |
| Minecart<br>Chest Minecart<br>Hopper Minecart<br>Bucket | ![knowledge] x9 ![order] x9 |
| `minecraft:items/overworld/intellectual_objects_studicious` |
| Banner Pattern (all variants)<br>Map<br>Item Frame<br>Written Book<br>Filled Map<br>Clock<br>Spyglass<br>Compass | ![knowledge] x9 ![order] x3 |
| `minecraft:items/overworld/intellectual_objects_unusual` |
| Glowing Item Frame<br>Ender Pearl | ![knowledge] x7 ![chaos] x1 |
| `minecraft:items/overworld/intellectual_objects` |
| Loom<br>Lead<br>Writeable Book<br>Dyes (all colours) | ![knowledge] x7 ![order] x5 |
| `minecraft:items/overworld/organic_plant_derived_artificial` |
| Bowl<br>String<br>Paper<br>Bundle<br>Sign (all variants)<br>Boat (all variants)<br>Rabbit Hide | ![order] x1 ![knowledge] x3 |
| `minecraft:items/overworld/refined_rocks_and_rock_derived` |
| Diamond | ![strength] x10 |
| Emerald | ![generosity] -x2 |
| Quartz | ![earth] x1.3 ![strength] -x1 ![darkness] x1 |
| Amethyst Shard | ![earth] -x0.1 ![order] x9 |
| Lapis Lazuli | ![power] x4 ![order] x5 |
| Raw Iron | ![focus] x2 ![earth] -x0.7 ![strength] x4 |
| Raw Copper | ![focus] x1.5 ![earth] -x0.7 ![strength] x4 |
| Raw Gold | ![focus] x0.5 ![earth] -x1.9 ![strength] -x2 ![order] x7 |
| Gold Nugget | ![earth] x0.1 ![chaos] x1 ![happiness] x1 |
| Iron Nugget | ![earth] x0.1 ![chaos] x1 ![generosity] x1 |
| Iron Ingot | ![focus] x7 ![earth] -x2 ![strength] x12 |
| Copper Ingot | ![focus] x6 ![earth] -x2 ![strength] x11 |
| Gold Ingot | ![focus] x2 ![earth] -x2.9 ![strength] -x1 ![order] x8 |
| `minecraft:items/overworld/special` |
| Nether Star | ![power] x19 |
| Armor Stand | ![power] x9 |
| Name Tag | ![knowledge] x10 |
| Book | ![knowledge] x1 |
| Shield | ![strength] x15 |
| Sugar | ![happiness] x1 |
| Totem of Undying | ![generosity] x16 |
| Heart of the Sea | ![kindness] x17 |
| Elytra | ![power] x1 ![focus] x2 ![air] x5 |
| Turtle Helmet | ![strength] x4 ![darkness] x1 |
| Stick | ![earth] x1 |
| Slime Ball | ![rot] x2 |
| Ink Sac | ![darkness] x4 |
| Glow Ink Sac | ![focus] x1 ![chaos] x3 |
| Nautilus Shell | ![water] x6 ![life] x3 |
| `minecraft:items/overworld/tools` |
| Shears<br>Pickaxe (all variants)<br>Shovel (all variants)<br>Axe (all variants)<br>Hoe (all variants) | ![order] -x2 ![kindness] x1 ![strength] x3 |
| `minecraft:items/overworld/uplifting_intellectual_trinkets` |
| Painting | ![happiness] x7 ![knowledge] x7 ![order] x4 ![focus] x2 |
| `minecraft:items/overworld/uplifting_trinkets` |
| Music Disc (all variants) | ![happiness] x7 ![focus] x2 |
| `minecraft:items/overworld/weapons` |
| Sword (all variants)<br>Trident<br>Crossbow | ![order] -x2 ![kindness] -x8 ![blood] x2 |

</details>

<details>
<summary>Underworld items</summary>

#### Underworld Items

| Item ID(s)                    | Traits                                       |
| ----------------------------- | -------------------------------------------- |
| `minecraft:items/underworld/clothing` |
| Netherite Helmet<br>Netherite Chestplate<br>Netherite Leggings<br>Netherite Boots | ![strength] x12 ![earth] -x0.5 ![generosity] -x1 ![blood] x2 ![darkness] x9 |
| `minecraft:items/underworld/organic_plant_derived_artificial` |
| Crimson Sign<br>Warped Sign | ![order] x1 ![knowledge] x3 ![blood] x4 ![darkness] x2 |
| `minecraft:items/underworld/organic_plant_derived` |
| Nether Wart<br>Warped Funfus on a Stick | ![darkness] x2 ![blood] x8 |
| `minecraft:items/underworld/refined_rocks_and_rock_derived` |
| Netherite Ingot | ![power] x7 ![order] x6 ![strength] x5 ![darkness] x7 |
| Netherite Scrap | ![power] x1 ![order] x1.5 ![strength] x1 ![darkness] x8 |
| Glowstone Dust | ![fire] x0.5 |
| Nether Brick | ![earth] -x1 ![chaos] x1 ![darkness] x3 |
| Blaze Rod | ![fire] x3.5 |
| Ghast Tear | ![water] x0.1 ![darkness] x5 |
| `minecraft:items/underworld/tools` |
| Netherite Shovel<br>Netherite Pickaxe<br>Netherite Axe<br>Netherite Hoe | ![order] -x2 ![kindness] -x3 ![strength] x13 ![darkness] x9 |
| `minecraft:items/underworld/weapons` |
| Netherite Sword | ![order] -x2 ![kindness] -x3 ![strength] x13 ![darkness] x9 ![blood] x4 |

</details>

<details>
<summary>Overworld Blocks</summary>

#### Overworld Blocks

| Item ID(s)                    | Traits                                       |
| ----------------------------- | -------------------------------------------- |
| `minecraft:blocks/overworld/conglomerate_artificial_materials_from_ground` |
| Cobblestone<br>Cobblestone Stairs<br>Cobblestone Slab<br>Cobblestone Wall<br>Mossy cobblestone Wall<br>Mossy cobblestone Stairs<br>Mossy cobblestone Slab<br>Cobbled deepslate Wall<br>Cobbled deepslate Stairs<br>Cobbled deepslate Slab<br>Sandstone Stairs<br>Sandstone<br>Chiseled Sandstone<br>Cut Sandstone<br>Sandstone Slab<br>Cut Sandstone Slab<br>Sandstone Wall<br>Smooth Sandstone Slab | ![earth] x1 ![chaos] x1
| `minecraft:blocks/overworld/conglomerate_materials_from_ground` |
| Congrete and Terracotta (all colours) | ![earth] x1 ![order] x1 ![knowledge] x4
| `minecraft:blocks/overworld/firey_matter` |
| Campfire<br>Soul Campfire | ![knowledge] x1 ![fire] x6 |
| `minecraft:blocks/overworld/frozen_materials` |
| Snow<br>Ice<br>Snow Block<br>Packed Ice<br>Blue Ice | ![ice] x3 ![water] x3 |
| `minecraft:blocks/overworld/glass_materials` |
| Glass<br>Tinted Glass<br>Glass Pane (all colours)<br>Stained Glass (all colours) | ![knowledge] x2 ![focus] x3 |
| `minecraft:blocks/overworld/light_emitting_materials` |
| Candle (all colours)<br>Soul Torch<br>Sea Lantern | ![knowledge] x2 ![fire] x1 |
| `minecraft:blocks/overworld/living_matter` |
| Sapling (all variants)<br>Leaves (all variants)<br>Grass<br>Fern<br>Azalea<br>Flowering Azalea<br>Seagrass<br>Sea Pickle<br>Dandelion<br>Poppy<br>Blue Orchid<br>Allium<br>Azure Bluet | ![earth] x1 ![life] x3 |
| `minecraft:blocks/overworld/loose_materials_from_ground` |
| Sand<br>Gravel<br>Concrete Powder (all colours) | ![earth] x1 ![chaos] x2 ![order] -x1 |
| `minecraft:blocks/overworld/materials_from_ground` |
| Grass Block<br>Dirt<br>Coarse Dirt<br>Podzol<br>Dirt Path<br>Clay<br>Ore (all variants)<br>Raw Ores (all variants)<br>Amethyst Block<br>Budding Amethyst<br>Block of Lapis Lazuli<br>Brick Slab<br>Bricks<br>Petrified Oak Slab<br>Amethyst Bud (all sizes)<br>Amethyst Cluster<br>Pointed Dripstone<br>Anvil (all variants)<br>Chiseled Quartz Block<br>Quartz Block<br>Quartz Bricks<br>Quartz Pillar<br>Quartz Stairs<br>Magma Block<br>Bone Block<br>Obsidian<br>Crying Obsidian<br>Prismarine<br>Prismarine Bricks<br>Dark Prismarine<br>Prismarine Stairs<br>Prismarine Brick Stairs<br>Dark Prismarine Stairs<br>Iron bars<br>Chain | ![strength] x2 ![earth] x1 ![power] -x0.5 |
| `minecraft:blocks/overworld/mechanical_powered` |
| Redstone Dust<br>Redstone Torch<br>Redstone Block<br>Activator Rail | ![knowledge] x1 ![power] x4 |
| `minecraft:blocks/overworld/machanical_with_organic_components` |
| Tnt<bt>Trapped Chest<br>Shulker Box (all colours)<br>Ladder<br>Bookshelf<br>Sculk Sensor<br>Chest<br>Crafting Table<br>Hay Block<br>Carved Pumpkin<br>Jack o lantern<br>Wooden Button (all variants)<br>Wooden Pressure Plate (all variants)<br>Wooden Door (all variants)<br>Wooden Trapdoor (all variants)<br>Wooden Fence Gate (all variants)<br>Composter<br>Barrel | ![knowledge] x1 ![order] x1 ![earth] x1 ![life] x1 |
| `minecraft:blocks/overworld/mechanical` |
| Level<br>Enchanting Table<br>End Rod<br>Stone Button<br>Polished Blackstone Button<br>Stone Pressure Plate<br>Polished Blackstone Pressure Plate<br>Light Weighted Pressure Plate<br>Heavy Weighted Pressure Plate<br>Ender Chest<br>Scaffolding<br>Respawn Anchor<br>Beacon<br>Piston<br>Sticky Piston<br>Torch<br>Observer<br>Hopper<br>Dispenser<br>Dropper<br>Lectern<br>Target<br>Conduit<br>Stonecutter<br>Bell<br>Lantern<br>Soul Lantern<br>Furnace<br>Smoker<br>Blast Furnace<br>Cartography Table<br>Fletching Table<br>Grindstone<br>Smithing Table<br>Lodestone<br>Brewing Stand<br>Cauldron<br>Flower Pot<br>Lightning Rod<br>Daylight Detector<br>Iron Door<br>Iron Trapdoor<br>Powered Rail<br>Detector Rail<br>Rail<br>Redstone Lamp<br>Note Block<br>Repeater<br>Comparator<br>Jukebox | ![knowledge] x3 ![order] x1 ![power] x0.5 |
| `minecraft:blocks/overworld/organic_dead_matter` |
| Dead Bush<br>Dead Coral Blocks (all variants)<br>Dead Coral Fans (all variants)<br>Dried Kelp Block<br>Heads and Skulls (all variants) | ![earth] x1 ![rot] x3 |
| `minecraft:blocks/overworld/organic_plant_derived_dark` |
| Dark Oak Leaves<br>Dark Oak Planks<br>Dark Oak Log (normal and stripped)<br>Dark Oak Wood (normal and stripped)<br>Dark Oak Slab<br>Dark oak Fence | ![earth] x2 ![life] x1 ![darkness] x1 |
| `minecraft:blocks/overworld/organic_plant_derived` |
| Wood Blocks (all variants except dark oak)<br>Sponge<br>Cobweb<br>Wool (all colours)<br>Kelp<br>Cake<br>Chorus Plant<br>Moss Carpet<br>Mossy Cobblestone<br>Mushroom Blocks<br>Mushroom Stew<br>Carpet (all colours)<br>Bed (all colours)<br>Slime Block<br>Honey Block<br>Honeycomb Block<br>Bee Nest<br>Beehive | ![earth] x2 ![life] x1 |
| `minecraft:blocks/overworld/organic_wet` |
| Wet Sponge | ![earth] x1 ![life] x1 ![water] x9 |
| `minecraft:blocks/overworld/refined_ores` |
| Coal Block<br>Emerald Block<br>Iron Block<br>Gold Block<br>Diamond Block<br>Netherite Block<br>Copper Blocks (all variants)<br>Copper Stairs (all variants)<br>Copper Slabs (all variants) | ![strength] x1 ![earth] x1 ![knowledge] x2 |
| `minecraft:blocks/overworld/refined_rocks_and_rock_derived` |
| Polished Granite (block, stairs, slab)<br>Polished Diorite (block, stairs, slab)<br>Polished Andestie (block, stairs, slab)<br>Polished Deepslate (block, stairs, slab, wall)<br>Chiseled Stone Bricks<br>Chiseled Deepslate | ![strength] x5 ![earth] x2 ![power] -x2 ![knowledge] x2 |
| `minecraft:blocks/overworld/rocks_and_rock_derived_with_life` |
| Mossy Stone Bricks (block, wall, stairs, slab) | ![strength] x2 ![earth] x1 ![power] -x2 ![life] x1 |
| `minecraft:blocks/overworld/rocks_and_rock_derived` |
| Stone (slab, stairs, smooth)<br>Granite<br>Diorite (stairs, slab, wall)<br>Andesite (stairs, slab, wall)<br>Deepslate (stairs, slab, wall)<br>Deepslate Tile (block, slab)<br>Calcite<br>Tuff<br>Dripstone<br>Stone Bricks<br>Prismarine (slab, brick slab)<br>Smooth Quartz<br>Sandstone (smooth, stairs, slab, wall)<br>Smooth Stone<br>End Stone<br>End Stone Bricks | ![strength] x4 ![earth] x4 ![power] -x1 |
| `minecraft:blocks/overworld/unusual_materials_from_ground` |
| Purpur (block, slab, pillar, stairs) | ![earth] x1 ![chaos] x8 |

</details>

<details>
<summary>Underworld Blocks</summary>

#### Underworld Blocks

| Item ID(s)                    | Traits                                       |
| ----------------------------- | -------------------------------------------- |
| `minecraft:blocks/underworld/conglomerate_artificial_materials_from_ground` |
| Red Sandstone<br>Cut Red Sandstone<br>Red Sandstone Stairs | ![darkness] x2 ![earth] -x1 ![chaos] x1 ![blood] x4 |
| `minecraft:blocks/underworld/glowing` |
| Glowstone | ![darkness] x2 ![earth] -x1 ![power] x2 ![blood] x4 |
| `minecraft:blocks/underworld/light_emitting_materials` |
| Shroomlight | ![fire] x1 ![blood] x1 ![rot] x1 |
| `minecraft:blocks/underworld/loose_materials_from_ground` |
| Soul Sand | ![darkness] x2 ![earth] -x1 ![chaos] x2 ![order] -x1 ![blood] x4 |
| `minecraft:blocks/underworld/materials_from_the_ground` |
| Netherack<br>Soul Soil<br>Basalt<br>Polished Basalt<br>Smooth Basalt<br>Red Nether Bricks<br>Nether Gold Ore<br>Nether Quartz Ore<br>Ancient Debris | ![darkness] x2 ![earth] -x1 ![power] -x0.5 ![blood] x4 |
| `minecraft:blocks/underworld/organic_plant_derived` |
| Warped Wood (planks, slab, pressure plate, button, door, trapdoor, fence gate, stem, hyphae, fungus, roots)<br>Crimson Wood (planks, slab, pressure plate, button, door, trapdoor, fence gate, stem, hyphae, fungus, roots)<br>Nether Wart Block<br>Warped Nether Wart Block | ![earth] x3 ![life] x1 ![blood] x3 |
| `minecraft:blocks/underworld/refined_rocks_and_rock_derived` |
| Chiseled Red Sandstone | ![strength] x5 ![earth] x2 ![power] -x2 ![knowledge] x2 ![darkness] x3 |
| `minecraft:blocks/underworld/rocks_and_rock_derived` |
| Blackstone (block, slab, stairs, wall)<br>Polished Blackstone (block, slab, stairs, wall, bricks)<br>Cracked Polished Blackstone Bricks<br>Nether Bricks (block, fence, stairs, wall, slab, cracked, chiseled)<br>Red Nether brick (wall, stairs, slab)<br>Red Sandstone (wall, slab)<br>Red Sand<br>Cut Red Sandstone Slab<br>Smooth Red Sandstone (block, stairs, slab) | ![strength] x1 ![earth] x1 ![power] -x1 ![blood] x3 ![darkness] x2 |

</details>

[life]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/life.png "Life Trait"
[kindness]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/kindness.png "Kindness Trait"
[happiness]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/happiness.png "Happiness Trait"
[generosity]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/generosity.png "Generosity Trait"
[earth]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/earth.png "Earth Trait"
[fire]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/fire.png "Fire Trait"
[ice]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/ice.png "Ice Trait"
[water]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/water.png "Water Trait"
[air]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/air.png "Air Trait"
[order]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/order.png "Order Trait"
[chaos]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/chaos.png "Chaos Trait"
[darkness]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/darkness.png "Darkness Trait"
[power]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/power.png "Power Trait"
[rot]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/rot.png "Rot Trait"
[famine]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/famine.png "Famine Trait"
[poison]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/poison.png "Poison Trait"
[blood]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/blood.png "Blood Trait"
[focus]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/focus.png "Focus Trait"
[knowledge]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/knowledge.png "Knowledge Trait"
[strength]: https://raw.githubusercontent.com/Sollace/Unicopia/1.20.2/src/main/resources/assets/unicopia/textures/gui/trait/strength.png "Strength Trait"