This is a page with the most common ways this plugin is used by admins or concepts that could help you achieve your goal. Most of them assume you already have a region created or have a whole world regenerating. Learn how to create a region [here](./Regions).

## Different behaviour per-region with the same block type

Make the same block type behave differently based on the region it's located in. This can be achieved relatively easily using the fact that more presets can target the same block type. We will define two presets with two different names and behaviours, but the same `target-material` property.

```yml
Blocks:
  diamond_1:
    target-material: DIAMOND_ORE
    regen-delay: 10
    replace-block: BEDROCK
    drop-item:
      type: diamond
      amount: 1
      name: "&3Diamond from mine 1"
  diamond_2:
    target-material: DIAMOND_ORE
    regen-delay: 20-30
    replace-block: cobblestone
    drop-item:
      type: diamond
      amount: 1-3
      name: "&9Diamond from mine 2"
```
*don't forget to reload the plugin with the changes you've made!* \
[Preset options explained](./Presets)

**Now assign** these presets to two different regions using `/blockregen region add <region name> <preset name>`.

## Using BlockRegen with WorldGuard

Use WorldGuard protection over a BlockRegen region. First create a BlockRegen region and a WorldGuard region overlapping each other.

Make a WorldEdit selection, then: \
run `/rg create <name>` to create a WorldGuard region named `<name>` \
run `/blockregen region set <name>` to create a BlockRegen region named `<name>` \
*the names don't have to be the same*

With the regions created, configure the WorldGuard region to allow `block-break` to non-members. This allows all players to mine in this region.

run `/rg flags three -g nonmembers block-break allow`

> [!WARNING]  
> Setting `block-break` to `allow` doesn't only allow players to mine, but also to destoy with TNTs and pistons. Make sure you know what you're doing. \
> More [here](https://worldguard.enginehub.org/en/latest/regions/flags/#protection-related). \
> \
> The ideal solution would be allowing only the player to break blocks. That was possible using [WorldGuardExtraFlags](https://www.spigotmc.org/resources/worldguard-extra-flags.4823/). Unfortunately it doesn't have such a flag anymore due to 1.13 release changes. More about that [here](https://github.com/aromaa/WorldGuardExtraFlags/issues/226).

With breaking allowed in the WorldGuard region, deny breaking other blocks than those configured in BlockRegen. \
`Settings.yml`
```yml
Disable-Other-Break: true
```
*don't forget to reload the plugin with the changes you've made!*

This should protect all other blocks except those that are supposed to be broken.

## Dropping items from custom item plugins

Dropping items from custom item plugins that have a drop command.

[MMOItems](https://www.spigotmc.org/resources/mmoitems.39267/) \
`Blocklist.yml`
```yml
Blocks:
  special_iron:
    target-material: iron_ore
    regen-delay: 10
    replace-block: cobblestone
    console-commands:
      - "mmoitems drop CONSUMABLE BURGER %block_world% %block_x% %block_y% %block_z%"
```
[More about the command](https://gitlab.com/phoenix-dvpmt/mmoitems/-/wikis/Commands)

[ItemsAdder](https://www.spigotmc.org/resources/%E2%9C%A8itemsadder%E2%AD%90emotes-mobs-items-armors-hud-gui-emojis-blocks-wings-hats-liquids.73355/) \
`Blocklist.yml`
```yml
Blocks:
  special_iron:
    target-material: iron_ore
    regen-delay: 10
    replace-block: cobblestone
    console-commands:
      - "iadrop myitems:red_block %block_x% %block_y% %block_z% %block_world% 1"
```
[More about the command](https://itemsadder.devs.beer/plugin-usage/commands)
  
## Farm with crops

A farm that allows players to break fully grown crops and regenerates into fresh seeds.

![BlockRegen Farm GIF](./blockregen_farm.gif)

`Blocklist.yml`
```yml
Blocks:
  wheat:
    # Specify block data to match fully grown and regenerate into seeds.
    target-material: wheat[age=7]
    regenerate-into: wheat[age=0]
    # Instantly replace with the regenerate-into material.
    regen-delay: 0
    natural-break: false
    # Deny vanilla drops to not drop seeds.
    # We regenerate the crop for the players already, he won't be planting it.
    drop-item:
      material: wheat
      amount: 1-3
  carrots:
    target-material: carrots[age=7]
    regenerate-into: carrots[age=0]
    regen-delay: 0
    natural-break: true
  potatoes:
    target-material: potatoes[age=7]
    regenerate-into: potatoes[age=0]
    regen-delay: 0
    natural-break: true
```
*don't forget to reload the plugin with the changes you've made!* \
[Preset options explained](./Presets)

## Mines similar to Hypixel Skyblock

Emulate Hypixel Skyblock mines. After mining an ore, replace it with stone and later with cobblestone.

![BlockRegen Hypixel mine GIF](./blockregen_hypixel.gif)

`Blocklist.yml`
```yml
Blocks:
  coal:
    target-material: coal_ore
    regenerate-into: stone
    regen-delay: 0
    natural-break: true
  stone:
    target-material: stone
    regenerate-into: cobblestone
    regen-delay: 0
    natural-break: true
  cobblestone:
    target-material: cobblestone
    replace-block: bedrock
    # Set a low chance of coal respawning to prevent players abusing the same location.
    regenerate-into: coal_ore:5;stone
    regen-delay: 10
    natural-break: true
```
*don't forget to reload the plugin with the changes you've made!* \
[Preset options explained](./Presets)

This has a few shortcomings compared to how the mines work at Hypixel:
- Cobblestone doesn't get replaced with stone after a while
  - Will get implemented in near future
- Places of appearance of ores aren't random
- There's no protection against mining the same spot (on Hypixel it stops dropping items after being mined a certain amount of times in a row)


