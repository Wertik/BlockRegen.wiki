Presets are sections of the `Blocklist.yml` file describing how certain blocks should be regenerated, what they should drop and more.

You can name the preset anything you want for you to easily identify it.

```yml
Blocks:
  mine_diamond:
    target-material: DIAMOND_ORE
    replace-block: STONE
    regen-delay: 10
    natural-break: true
```
*a preset named `mine_diamond` that regenerates diamond ore through stone after 10 seconds and drops the natural drops*

## Options for presets

All options are optional, if not provided their default values are used. At least one option has to be specified due to the nature of the YAML parser.

<a id="target-material" name="target-material" href="#target-material">`target-material`</a> The material of the block to regenerate, multiple presets can target the same material. That allows us to define different presets in more regions for the same block.

The value has to be a valid block material as after the 1.13 material flattening. Find a list of valid materials [here](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java).

```yml
target-material: DIAMOND_ORE
```

Multiple materials can be provided. If any of them match the block, it's regenerated according to this preset.

```yml
target-material: COAL_ORE;IRON_ORE;GOLD_ORE
```

The name of the section can be used to define this property instead. However that removes the option to define multiple presets with the same target material.

```yml
Blocks:
  DIAMOND_ORE:
    replace-block: STONE
    regen-delay: 10
    natural-break: true
```
*a preset that regenerated diamond ore through stone after 10 seconds and drops the default drops*

Star expansion can be used to easily target blocks whose names end the same way.

```yml
target-material: *_ORE
```
*target all ores*

This can be used while listing multiple materials as well.
```yml
target-material: *_ORE;STONE;COBBLESTONE
```

<a id="replace-block" name="replace-block" href="#replace-block">`replace-block`</a> The material to replace the block with when regenerating.

```yml
replace-block: STONE
```
Default: `AIR`

[Supports dynamic materials](#dynamic-materials)

<a id="regen-delay" name="regen-delay" href="#regen-delay">`regen-delay`</a> The time in seconds after which the block should be regenerated into the `regenerate-into` material specified.
```yml
regen-delay: 10
```

Value of `0` regenerates the block immediately without replacing it with `replace-block`.

Value of `-1` doesn't start the block's regeneration. This feature is meant to support manual regeneration (or scheduled through other plugins) with the `/blockregen regen` command.

Default: `3`

[Supports dynamic amount](#dynamic-amount)

<a id="regenerate-into" name="regenerate-into" href="#regenerate-into">`regenerate-into`</a> Block material to regenerate the block into after the regeneration period specified by `regen-delay` has ended.

Default: the original type of the block

[Supports dynamic materials](#dynamic-materials)

<a id="money" name="money" href="#money">`money`</a> Vault money reward the player should be given when breaking the block.

<a id="console-commands" name="console-commands" href="#console-commands">`console-commands`</a> Console commands to be fired when this block is broken.

Allows to specify a chance for each command.

```yml
console-commands:
- "50 ; say Hello!"
```

[Supports placeholders](#placeholders)

<a id="player-commands" name="player-commands" href="#player-commands">`player-commands`</a> Player commands to be fired when this block is broken.

Allows to specify a chance for each command.

```yml
player-commands:
- "50 ; me Hello!"
```

[Supports placeholders](#placeholders)

<a id="tool-required" name="tool-required" href="#tool-required">`tool-required`</a> A list of tool materials this block can be broken with.

You can supply multiple different materials seperated by a comma.

```yml
tool-required: DIAMOND_PICKAXE, IRON_PICKAXE
```
*the player would have to have a diamond or an iron pickaxe*

<a id="enchants-required" name="enchants-required" href="#enchants-required">`enchants-required`</a> List of enchantments the tool is required to have in order to be allowed to break the block.

Multiple enchants with levels separated by a comma.

```yml
enchants-required: FORTUNE;2, MENDING
```
*a player would have to have a tool with fortune 2 and mending*

<a id="jobs-check" name="jobs-check" href="#jobs-check">`jobs-check`</a> A list of job levels required in order to break this block.

Requires Jobs Reborn installed.

```yml
jobs-check: Farmer;2
```

<a id="particles" name="particles" href="#particles">`particles`</a> Particle to display when the block is broken.

Valid options: `flame_crown`, `witch_spell`, `fireworks`, `mystic_glare`, `sparkle_burst`

```yml
particles: flame_crown
```

<a id="regeneration-particles" name="regeneration-particles" href="#regeneration-particles">`regeneration-particles`</a> Particle to display when the block is regenerated.

Valid options: `flame_crown`, `witch_spell`, `fireworks`

```yml
regeneration-particles: flame_crown
```

<a id="sound" name="sound" href="#sound">`sound`</a> Sound to play when the block is broken.

Valid options [here](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XSound.java#L63).

```yml
sound: AMBIENT_UNDERWATER_ENTER
```

<a id="natural-break" name="natural-break" href="#natural-break">`natural-break`</a> When enabled, the usual drops and experience are dropped when the block is broken.

Default: `true`

<a id="drop-naturally" name="drop-naturally" href="#drop-naturally">`drop-naturally`</a> When disabled (`false`), attempts to place block drops directly into the players inventory. If it's full, drops it on the ground as usual.

When enabled, drops the items from the block as normal.

Default: `true`

<a id="apply-fortune" name="apply-fortune" href="#apply-fortune">`apply-fortune`</a> When disabled (`false`), doesn't apply fortune to custom drops.

Default: `true`

<a id="handle-crops" name="handle-crops" href="#handle-crops">`handle-crops`</a> When a block is broken under a crop, regenerate it as well. If a multiblock crop (cactus, sugarcane, bamboo,...) is broken, the plugin handles all of their blocks and regenerates them (according to the [`regenerate-whole`](#regenerate-whole) setting). Setting it to `false` disables these behaviours.

Default: `true`

<a id="regenerate-whole" name="regenerate-whole" href="#regenerate-whole">`regenerate-whole`</a> When a multiblock crop is broken (cactus, sugar cane, bamboo,...) regenerate all of its blocks. When set to `false`, only the base block regenerates if broken.

Default: `false`

<a id="check-solid-ground" name="check-solid-ground" href="#check-solid-ground">`check-solid-ground`</a> When a block is broken under any crop, check for solid ground under the crop when regenerating. If the block under the crop is regenerating, wait for it.

Default: `true`

<a id="disable-physics" name="disable-physics" href="#disable-physics">`disable-physics`</a> Disable physics of blocks around this block. Useful for placing blocks above or on these blocks and making sure they stay after regeneration / replacement.

Default: `false` \
Only available on versions `>=1.13.2`

<a id="drop-item" name="drop-item" href="#drop-item">`drop-item`</a> Items that should drop from the block whene it's broken.

```yml
drop-item:
  material: DIAMOND
  name: "&3Special diamond"
  amount: 1-3
  lores:
    - ""
    - "&7Mined by &a%player%"
    - ""
```
*drop 1 to 3 diamonds with a special name and lore*

Multiple items can be supplied.

```yml
drop-item:
  diamond:
    material: DIAMOND
    name: "&3Special diamond"
    amount: 1-3
    lores:
      - ""
      - "&7Mined by &a%player%"
      - ""
  stone:
    material: STONE
```
*drop 1 to 3 special diamonds along with a stone*

[More about drops](#drops)

<a id="preset.conditions" name="preset.conditions" href="#preset.conditions">`conditions`</a> Conditions to allow breaking this block.

```yml
mine_diamond:
  target-material: diamond_ore
  regen-delay: 3
  conditions-message: "You have to get stronger to mine this block..."
  conditions:
    tool:
      material: diamond_pickaxe
    placeholder: "%player_y% < 100"
```
*if the player doesn't have a diamond pickaxe and isn't below 100, the message is sent to him*

A placeholder -- `%condition%` contains a reasonable-enough representation of the conditions.

[More about conditions](#conditions)

<a id="preset.conditions-message" name="preset.conditions-message" href="#preset.conditions-message">`conditions-message`</a> A message to send when the conditions fail the check.

```yml
mine_diamond:
  target-material: diamond_ore
  regen-delay: 3
  conditions:
    tool:
      material: diamond_pickaxe
    placeholder: "%player_y% < 100"
```

## General features

Note that these features are supported within options that have them listed on this page.

### Node data (Block data)

Node data represents extra properties certain blocks can have - crop age, log rotation, etc.. BlockRegen supports only a selection of these.

For use in materials, provide them in square brackets after the material name
```yml
regenerate-into: wheat[age=3]
```

When used in `target-material`, only blocks matching all specified properties will be regenerated.

In order to get the correct node data to use for configuration, use the command `/blockregen check`.

#### Available node data properties

| key | values | description | version notes |
| -- | -- | -- | -- |
| `facing` | `NORTH`, `EAST`, `SOUTH`, `WEST`, `UP`, `DOWN`, `NORTH_EAST`, `NORTH_WEST`, `SOUTH_EAST`, `SOUTH_WEST`, `WEST_NORTH_WEST`, `NORTH_NORTH_WEST`, `NORTH_NORTH_EAST`, `EAST_NORTH_EAST`, `EAST_SOUTH_EAST`, `SOUTH_SOUTH_EAST`, `SOUTH_SOUTH_WEST`, `WEST_SOUTH_WEST` | direction for directionable blocks | |
| `age` | integer `<0; max age>`, max age depends on the crop | crop age | |
| `skull` | [explained here](#skull-textures) | skull texture for a player head | |
| `stairShape` | `STRAIGHT`, `INNER_LEFT`, `INNER_RIGHT`, `OUTER_LEFT`, `OUTER_RIGHT` | stair shape for stairs | `>=1.13` |
| `axis` | `X`, `Y`, `Z` | axis for orientable blocks | `>=1.13` |
| `powered` | `true`, `false` | whether a powerable block is powered | `>=1.13` |
| `instrument` | `PIANO`, `BASS_DRUM`, `SNARE_DRUM`, `STICKS`, `BASS_GUITAR`, `FLUTE`, `BELL`, `GUITAR`, `CHIME`, `XYLOPHONE`, `IRON_XYLOPHONE`, `COW_BELL`, `DIDGERIDOO`, `BIT`, `BANJO`, `PLING`, `ZOMBIE`, `SKELETON`, `CREEPER`, `DRAGON`, `WITHER_SKELETON`, `PIGLIN`, `CUSTOM_HEAD` | note block instrument | `>=1.13` |
| `noteId` | byte, `<0; 255>` | internal note id of a note block note | `>=1.13` |
| `octave` | integer, `<0; max int>` | octave of a note block note | `>=1.13` |
| `tone` | `C`, `D`, `E`, `F`, `G`, `A`, `B`, `C` | tone of a note block note | `>=1.13` |
| `sharped` | `true`, `false` | whether a note block note is sharped | `>=1.13` |
| `rotation` | `NORTH`, `EAST`, `SOUTH`, `WEST`, `UP`, `DOWN`, `NORTH_EAST`, `NORTH_WEST`, `SOUTH_EAST`, `SOUTH_WEST`, `WEST_NORTH_WEST`, `NORTH_NORTH_WEST`, `NORTH_NORTH_EAST`, `EAST_NORTH_EAST`, `EAST_SOUTH_EAST`, `SOUTH_SOUTH_EAST`, `SOUTH_SOUTH_WEST`, `WEST_SOUTH_WEST` | blocks that have a rotation | `>=1.13` |
| `waterlogged` | `true`, `false` | waterlogged state | `>=1.13` |
| `species` | `GENERIC`, `REDWOOD`, `BIRCH`, `JUNGLE`, `ACACIA`, `DARK_OAK` | tree species of wood | `<1.13` |
| `inverted` | `true`, `false` | whether stairs are inverted or not | `<1.13` |
| `flowerAmount` | integer `<0; max amount>`, max amount is 4 by default | `>=1.20` |
| `half` | `TOP`, `BOTTOM` | `>=1.13` |

#### Skull textures

Skull textures are supported through the `skull` node data property. This can contain base64, player UUID, player name or a url (for ex. from https://minecraft-heads.com/custom-headshttps://minecraft-heads.com/custom-heads).

```yml
regenerate-into: player_head[skull=Wertik1206]
```

```yml
regenerate-into: player_head[skull=365fbf1d-fb5b-3275-8d48-1c35666ba4f1]
```

```yml
replace-block: player_head[skull=eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvY2IyOWNmM2JmMmYyNzk1MzM4OGQ5NTYzYmY5ZTgzYmIxYWVkZmM0NzA1ZjNmYTdjNzc0OGYwYTc5NzY2Y2Q5ZSJ9fX0]
```

### Dynamic materials

In most cases multiple materials can be provided.
```yml
regenerate-into: DIAMOND_ORE;GOLD_ORE
```
*regenerate into diamond or gold ore with a 50/50 chance*

You can split a 100% chance between these. The rest is split between other materials without chance provided.
```yml
regenerate-into: DIAMOND_ORE:32.5;GOLD_ORE:20;IRON_ORE
```
*regenerate into diamond ore with a 32.5% chance, gold ore with a 20% chance or iron ore with a 47.5% chance*

### Dynamic amount

Amounts can be provided with a range. A random value will be generated within the bounds given.
```yml
regen-delay: 10-30
```
*regenerate after 10 to 30 seconds*

### Placeholders

Some placeholders are provided be default.
| Placeholder | Description |
| -- | -- |
| `%player%` | Name of the player. |
| `%player_x%` | X coordinate of the player. |
| `%player_y%` | y coordinate of the player. |
| `%player_z%` | z coordinate of the player. |
| `%player_world%` | World name of the player. |
| `%block_x%` | X coordinate of the broken block. |
| `%block_y%` | y coordinate of the broken block. |
| `%block_z%` | z coordinate of the broken block. |
| `%block_world%` | World name of the broken block. |

PlaceholderAPI placeholders are supported when the plugin is installed.

### Conditions

Properties in a section can either be in conjuctive form (all of them have to be true) or disjunctive (at least one has to be true). The base section and any other are always in a conjuctive form.

```yml
conditions:
  tool:
    material: DIAMOND_PICKAXE
  placeholder: "%player_y% < 100"
```
*the tool has to be of the material diamond pickaxe AND the value of %player_y% placeholder has to be below 100*

When listed (a line starts with `-`), conditions are in disjunctive form.

```yml
conditions:
  tool:
    material:
      - DIAMOND_PICKAXE
      - GOLDEN_PICKAXE
```
*the tool has to be either a diamond pickaxe or a golden one*

The relation between conditions can be changed with `any` and `all` sections.

```yml
conditions:
  any:
    - tool:
        material: DIAMOND_PICKAXE
    - placeholder: "%player_y% < 100"
```
*the tool is diamond pickaxe OR the player's y is below 100*

```yml
conditions:
  placeholder:
    all:
      - "%player_y% > 100"
      - "%block_y% < 100"
```
*the player has to be above y 100 and the block below y 100*

Conditions can be negated by prepending `^` to the name of the section.

```yml
conditions:
  ^tool:
    material: DIAMOND_PICKAXE
```
*the tool can be anything but a diamond pickaxe*

Available default conditions: `placeholder`, `tool` (`material`, `enchants`), `chance`.

`placeholder` Allows a comparative math expression with placeholders. ex.: `%player_y% > 10`, `%player_y% <= %player_x%`. Available operators: `<`, `>`, `<=`, `>=`, `==`, `!=`.

`tool` Compares against the player's tool. Available options: `material`, `enchants`.

`tool.material` Compares against the tool material.

`tool.enchants` Allows for comparative expressions with levels of the enchantments.
```yml
tool:
  material: DIAMOND_PICKAXE
  enchants:
    - FORTUNE > 2
    - EFFICIENCY > 2
```

`chance` Chance out of 100% that this condition matches. ex.: `chance: 40`.

Conditions from other plugins are supported, check out the [compatibility page](./Compatibility-with-other-plugins) for available plugin integrations.

```yml
conditions:
  ia/tool: myitems:cool_pickaxe
```

### Drops

There are two types of drops: vanilla and externally provided drops from other plugins. Options below are applicable to both.

<a id="amount" name="amount" href="#amount">`amount`</a>
Amount of the item to drop.

[Supports dynamic amount](#dynamic-amount)

<a id="drop-naturally" name="drop-naturally" href="#drop-naturally">`drop-naturally`</a> Whether to add the item into the players inventory directly. This option overrides setting [drop-naturally](#drop-naturally) on the preset.

<a id="exp" name="exp" href="#exp">`exp`</a> Experience to drop. The amount and whether to add the experience into the players inventory directly.

```yml
exp:
  drop-naturally: true
  amount: 10-100
```

[Supports dynamic amount](#dynamic-amount)

<a id="chance" name="chance" href="#chance">`chance`</a> Chance out of 100% that this item gets dropped.

```yml
chance: 10.2
```

[Supports dynamic amount](#dynamic-amount)

Conditions can be applied to drops.

```yml
diamond:
  material: diamond
  amount: 1-3
  conditions:
    tool:
      material: diamond_pickaxe
```

[More about condititons](#conditions)

#### Vanilla drops

Options for vanilla minecraft drops.

<a id="material" name="material" href="#material">`material`</a> The material of the dropped item.

<a id="custom-model-data" name="custom-model-data" href="#custom-model-data">`custom-model-data`</a> Custom model data, works on versions above 1.14.

<a id="name" name="name" href="#name">`name`</a> Custom name, [supports placeholders](#placeholders), colors and hex (through the [console format](https://alonsoaliaga.github.io/generator/)).

```yml
name: "§x§d§6§6§e§0§1Sand"
```

<a id="item-model" name="item-model" href="#item-model">`item-model`</a> The path to a custom model in the loaded resource pack. Available on 1.21.2+.

More [here](https://minecraft.wiki/w/Data_component_format#item_model).

```yml
item-model: "/assets/minecraft/items/iron_ingot"
```

<a id="lores" name="lores" href="#lores">`lores`</a> Custom lore, a list of lines, [supports placeholders](#placeholders), colors and hex (through the [console format](https://alonsoaliaga.github.io/generator/)).

```yml
lores:
  - "§x§d§6§6§e§0§1Sand"
```

<a id="enchants" name="enchants" href="#enchants">`enchants`</a> Enchantments to apply to the item. A list of enchants with their levels seperated by a colon.

```yml
enchants:
  - FORTUNE:2
  - UNBREAKING:2
```

<a id="flags" name="flags" href="#flags">`flags`</a> Item flags to apply to the item. Find options [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).

```yml
flags:
  - HIDE_ENCHANTS
```

**Example**

```yml
material: DIAMOND
amount: 1-3
name: "&3Special diamond"
lores:
  - "&7Mined by §x§2§a§8§8§d§6%player%"
drop-naturally: false
enchants:
  - FORTUNE:2
flags:
  - HIDE_ENCHANTS
exp:
  amount: 10-30
  drop-naturally: true
chance: 10
```
*drops a very special diamond with a chance of 10%*

#### External drops

Drops from other plugins.

<a id="item" name="item" href="#item">`item`</a> identification of the item with the plugin. Has to start with a [plugin prefix](./Compatibility-with-other-plugins#plugin-prefix).

**Example**

```yml
item: ia:myitems:red_block
amount: 2
chance: 25
drop-naturally: true
```
*puts 2 ItemsAdder items `myitems:red_block` with a chance of 25% into the player's inventory*

**Examples**

```yml
regenerate-into: oraxen:caveblock
```

```yml
drop-item:
  item: ia:myitems:red_block
```

## Examples

Complete configured presets with descriptions.

`Blocklist.yml`
```yml
Blocks:
  diamond:
    target-material: DIAMOND_ORE  
    replace-block: STONE:30;COBBLESTONE
    console-commands:
      - "give %player% minecraft:stick 1"
    tool-required: DIAMOND_PICKAXE
    enchant-required: UNBREAKING;1
    particles: flame_crown
    sound: BLOCK_ANVIL_BREAK
    regen-delay: 10-30
    drop-naturally: false
    natural-break: false
    drop-item:
      special_diamond:
        material: DIAMOND
        amount: 1-3
        name: "&3Special diamond"
        lores:
          - "&7Mined by §x§2§a§8§8§d§6%player%"
        drop-naturally: false
        enchants:
          - FORTUNE:2
        flags:
          - HIDE_ENCHANTS
        exp:
          amount: 10-30
          drop-naturally: true
        chance: 10
      cobblestone:
        material: COBBLESTONE
```
*when diamond ore is broken - check that the player has the right tool (diamond pickaxe with unbreaking >= 1). replace the block with either stone or cobblestone based on a 30/70 chance. run a give console command. show the flame_crown particles. play anvil break sound. drop a special diamond on a 10% chance and a stone in all cases. regenerate back into diamond ore after 10-30 seconds.*
