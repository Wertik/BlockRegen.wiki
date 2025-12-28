List of plugins currently compatible with BlockRegen or notes about those that are not. If you find any incompatible plugins that would make sense to be added, reach out on discord.

# Plugin prefixes

Materials, drop items and conditions provided by other plugins have to contain a prefix that tells BlockRegen which plugin provides it. Each supported plugin has an assigned prefix according to the table below.

| Plugin | Prefix | Provided features |
| -- | -- | -- |
| MMOItems | `mmoitems` | materials, conditions |
| Oraxen | `oraxen` | materials, drops, conditions |
| Nexo | `nexo` | materials, conditions |
| ItemsAdder | `ia` | materials, drops, conditions |
| Jobs | `jobs` | condititons |
| MythicMobs | `mythic` | drops |

# MMOItems

[Plugin page](https://www.spigotmc.org/resources/mmoitems.39267/)

Custom MMOItems blocks are supported for block materials. To use them, prefix the custom block id with `mmoitems:`.

```yml
target-material: mmoitems:5
```

In order to drop custom items [use the command](./Usage-examples#dropping-items-from-custom-item-plugins).

MMOItems items can be used in [tool conditions](./Presets#conditions) with the key `mmoitems/tool` and the item's id.

```yml
mmoitems/tool: 5
```

# MythicMobs

[Plugin page](https://mythiccraft.io/index.php?resources/mythicmobs.1/)

MythicMobs items are supported in external drops with the prefix `mythic`. More [here](./Presets#external-drops).

# Oraxen

[Plugin page](https://oraxen.com/)

Custom Oraxen blocks are supported for block materials. To use them, prefix the custom block id with `oraxen:`.

```yml
target-material: oraxen:caveblock
```

Oraxen items are also supported for drop items. More [here](./Presets#external-drops).

Oraxen items can be used in [tool conditions](./Presets#conditions) with the key `oraxen/tool` and the item's id.

```yml
oraxen/tool: cool_pickaxe
```

# Nexo

[Plugin page](https://polymart.org/resource/nexo.6901)

Custom Nexo blocks are supported for block materials. To use them, prefix the custom block id with `nexo:`.

```yml
target-material: nexo:caveblock
```

Nexo items are not supported for drop items. Try using a command from nexo to drop them instead.

Note: setting `natural-break: false` in BlockRegen will not disable Nexo drops. Do that through the Nexo configuration.

Nexo items can be used in [tool conditions](./Presets#conditions) with the key `nexo/tool` and the item's id.

```yml
nexo/tool: cool_pickaxe
```

# ItemsAdder

[Plugin page](https://www.spigotmc.org/resources/%E2%9C%A8itemsadder%E2%AD%90emotes-mobs-items-armors-hud-gui-emojis-blocks-wings-hats-liquids.73355/)

Custom ItemsAdder blocks are supported for block materials. To use them, prefix the custom block namespaced id with `ia:`.

```yml
target-material: ia:myitems:red_block
```

It's recommended to set `natural-break: false`. Default items from the block would be dropped otherwise.

ItemsAdder items are also supported for drop items. More [here](./Presets#external-drops)

ItemsAdder items can be used in [tool conditions](./Presets#conditions) with the key `ia/tool` and the item's id.

```yml
ia/tool: myitems:cool_pickaxe
```

# Enchantment plugins

Most enchantment plugins should be compatible with BlockRegen.

Tested plugins & enchantments:
- [EcoEnchants](https://www.spigotmc.org/resources/ecoenchants-%E2%AD%95-250-enchantments-%E2%9C%85-create-custom-enchants-%E2%9C%A8-essentials-cmi-support.79573/) AutoSmelt
- [CrazyEnchantments](https://hangar.papermc.io/CrazyCrew/CrazyEnchantments) AutoSmelt
- [AdvancedEnchantments](https://www.spigotmc.org/resources/1-17-1-21-4-%E2%AD%95-advancedenchantments-%E2%AD%90-500-custom-enchants-%E2%AD%90create-custom-enchantments-%E2%9C%85.43058/) - 3x3 mining (community tested)
- [ExcellentEnchants](https://www.spigotmc.org/resources/excellentenchants-%E2%AD%90-75-vanilla-like-enchantments.61693/) - Smelter, Veinminer

# VeinMiner

[Plugin page](https://www.spigotmc.org/resources/veinminer.12038/)

Tested, fully compatible.

# CubCustomDrops

[Plugin page](https://www.spigotmc.org/resources/custom-drops-1-13-1-16-easy-to-use-hard-not-to-want.71153/)

Mostly compatible with the exception of cancelling vanilla drops, that feature breaks regeneration altogether. The way to work around this is setting `natural-break: false` in BlockRegen and allowing vanilla drops for the block in CubCustomDrops. This way the vanilla drops don't get dropped, but you still get the custom drops.

# AutoPickup

[Plugin page](https://www.spigotmc.org/resources/autopickup-1-21-support.70157/)

Unfortunately the plugin duplicates drops and there isn't much that could be done from the side of BlockRegen.
