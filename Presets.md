Presets are sections of the `Blocklist.yml` file describing how certain blocks should be regenerated, what they should drop and many more options.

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

Options denoted with `*` are required.

### target-material

The material of the block to regenerate, multiple presets can target the same material. That allows us to define different presets in more regions for the same block.

The value has to be a valid block material.

The name of the section can be used to define this property instead. However that removes the option to define multiple presets with the same target material.

```yml
Blocks:
  DIAMOND_ORE:
    replace-block: STONE
    regen-delay: 10
    natural-break: true
```
*a preset that regenerated diamond ore through stone after 10 seconds and drops the default drops*

### replace-block*

The material to replace the block with when regenerating.
```yml
replace-block: STONE
```

[Supports dynamic materials](#dynamic-materials)

### regen-delay*

The time in seconds after which the block should be regenerated into the `regenerate-into` material specified.
```yml
regen-delay: 10
```

[Supports dynamic amount](#dynamic-amount)

### regenerate-into

Block material to regenerate the block into after the regeneration period specified by `regen-delay` has ended.

[Supports dynamic materials](#dynamic-materials)

### money

Vault money reward the player should be given when breaking the block.

### console-commands

Console commands to be fired when this block is broken.

[Supports placeholders](#placeholders)

### player-commands

Player commands to be fired when this block is broken.

[Supports placeholders](#placeholders)

-- WIP --
More options missing, check out the default [Blocklist.yml](https://github.com/Wertik/BlockRegen/blob/master/blockregen-plugin/src/main/resources/Blocklist.yml)

## General features

Note that these features are supported within options that have them listed on this page.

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
| %player% | Name of the player. |

PlaceholderAPI placeholders are supported when the plugin is installed.

