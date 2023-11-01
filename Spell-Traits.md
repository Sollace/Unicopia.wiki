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
| Hay Fries                     | ![life] x1 ![earth] x2                       | Crystal Shard                                                                      | ![order] x2 ![power] x6            |
| Wheat Worms                   | ![life] x4 ![earth] x6                       | Gemstone                                                                           | ![order] x1 ![power] -x1           |
| Cider                         | ![chaos] x1 ![darkness] x1                   | Pebbles                                                                            | ![earth] x3                        |
| Juice                         | ![chaos] -x1 ![darkness] -x9                 | Rock                                                                               | ![earth] x6                        |
| Burned Juice                  | ![chaos] -x1 ![darkness] -x19                | Weird Rock                                                                         | ![earth] x16 ![chaos] x9           |
|                               |                                              | Rock Stew                                                                          | ![earth] x9 ![chaos] x16           |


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