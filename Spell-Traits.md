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

### `unicopia:edible_plant_based`

| Item ID                 | Traits    |
| ----------------------- | --------- |
| Granny Smith Apple      | ![life] x3   |
| Sweet Apple Acres Apple | ![life] x3   |
| Sour Apple              | ![life] x3   |
| Zap Apple               | ![chaos] x5  |
| Rotten Apple            | ![rot] x2    |
| Cooked Zap Apple        | ![chaos] x10 |
| Daffodile Daisy Sandwich | ![life] x2<br>![earth] x1 |
| Hay Burger              | ![life] x2<br>![earth] x1 |
| Hay Fries               | ![life] x1<br>![earth] x2 |
| Wheat Worms             | ![life] x4<br>![earth] x6 |
| Cider                   | ![chaos] x1<br>![darkness] x1 |
| Juice                   | ![chaos] -x1<br>![darkness] -x9 |
| Burned Juice            | ![chaos] -x1<br>![darkness] -x19 |

### `unicopia:from_the_ground`

| Item ID                 | Traits    |
| ----------------------- | --------- |
| Crystal Heart           | ![order] x19<br>![power] x17 |
| Crystal Shard           | ![order] x2<br>![power] x6 |
| Gemstone                | ![order] x1<br>![power] -x1 |
| Pebbles                 | ![earth] x3 |
| Rock                    | ![earth] x6 |
| Weird Rock              | ![earth] x16<br>![chaos] x9 |
| Rock Stew               | ![earth] x9<br>![chaos] x16 |

### `unicopia:from_the_sky`

| Item ID                 | Traits    |
| ----------------------- | --------- |
| Pegasus Feather         | ![life] x1<br>![air] x9<br>![kindness] x10 |
| Gryphon Feather         | ![life] x1<br>![air] x9<br>![kindness] -x6 |

### `unicopia:organic_plant_derived`

| Item ID(s)              | Traits    |
| ----------------------- | --------- |
| Zap Leaves<br>Zap Log<br>Stripped Zap Log<br>Zap Wood<br>Stripped Zap Wood<br> | ![earth] x2<br>![life] x1<br>![chaos] x3 |
| Granny Smith Apple Leaves<br>Sweet Apple Acre Leaves<br>Sour Apple Leaves<br>Mango | ![earth] x2<br>![life] x1 |

### `unicopia:uplifting_trinkets`

| Item ID                 | Traits    |
| ----------------------- | --------- |
| Music Disc (Crusade)    | ![order] x10<br>![happiness] x9 |
| Music Disc (Pet)        | ![order] x10<br>![kindness] x8<br>![focus] x9 |
| Music Disc (Popular)    | ![order] x10<br>![generosity] x8<br>![focus] x9 |
| Music Disc (Funk)       | ![chaos] -x10 |
| Bangle of Comradery     | ![generosity] x1<br>![order] x2<br>![happiness] x1 |

### `unicopia:special`

| Item ID                 | Traits    |
| ----------------------- | --------- |
| Empty Jar               | ![air] x9 |
| Cloud in a Jar          | ![air] x8<br>![water] x6 |
| Storm in a Jar          | ![air] x8<br>![water] x6<br>![power] x9 |
| Lightning in a Jar      | ![air] x8<br>![water] x6<br>![power] x9 |
| Zap Apple Jam Jar       | ![air] x8<br>![chaos] x6 |
| Mug                     | ![earth] x1<br>![order] x1 |
| Golden Feather          | ![order] x16<br>![chaos] -x14 |
| Butterfly               | ![darkness] x4<br>![blood] x7 |
| Spellbook               | ![power] x18<br>![darkness] x7 |
| Wings of Icarus         | ![power] x18<br>![order] x10<br>![power] x9 |
| Alicorn Amulet          | ![strength] x23<br>![order] -x10<br>![power] x11<br>![darkness] x2 |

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