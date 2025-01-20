List of plugins currently compatible with BlockRegen or notes about those that are not. If you find any incompatible plugins that would make sense to be added, reach out on discord.

# MMOItems

[Plugin page](https://www.spigotmc.org/resources/mmoitems.39267/)

Custom MMOItems blocks are supported for block materials. To use them, prefix the custom block id with `mmoitems:`.

```yml
target-material: mmoitems:5
```

In order to drop custom items [use the command](https://github.com/Wertik/BlockRegen/wiki/Scenarios#dropping-items-from-custom-item-plugins).

MMOItems items can be used in [tool conditions](https://github.com/Wertik/BlockRegen/wiki/Presets#conditions) with the key `mmoitems/tool`.

# Oraxen

[Plugin page](https://oraxen.com/)

Custom Oraxen blocks are supported for block materials. To use them, prefix the custom block id with `oraxen:`.

Oraxen items are also supported for drop items. More [here](./Presets.md#external-drops)

Oraxen items can be used in [tool conditions](https://github.com/Wertik/BlockRegen/wiki/Presets#conditions) with the key `oraxen/tool`.

# Nexo

[Plugin page](https://polymart.org/resource/nexo.6901)

Custom Nexo blocks are supported for block materials. To use them, prefix the custom block id with `nexo:`.

```yml
target-material: nexo:caveblock
```

Note: setting `natural-break: false` in BlockRegen will not disable Oraxen drops. Do that through Oraxen configuration.

Nexo items can be used in [tool conditions](https://github.com/Wertik/BlockRegen/wiki/Presets#conditions) with the key `nexo/tool`.

# ItemsAdder

[Plugin page](https://www.spigotmc.org/resources/%E2%9C%A8itemsadder%E2%AD%90emotes-mobs-items-armors-hud-gui-emojis-blocks-wings-hats-liquids.73355/)

Custom ItemsAdder blocks are supported for block materials. To use them, prefix the custom block namespaced id with `ia:`.

```yml
target-material: ia:myitems:red_block
```

ItemsAdder items are also supported for drop items. More [here](./Presets.md#external-drops)

ItemsAdder items can be used in [tool conditions](https://github.com/Wertik/BlockRegen/wiki/Presets#conditions) with the key `ia/tool`.

# Enchantment plugins

Most enchantment plugins should be compatible with BlockRegen.

Tested plugins & enchantments:
- [EcoEnchants](https://www.spigotmc.org/resources/ecoenchants-%E2%AD%95-250-enchantments-%E2%9C%85-create-custom-enchants-%E2%9C%A8-essentials-cmi-support.79573/) AutoSmelt
- [CrazyEnchantments](https://hangar.papermc.io/CrazyCrew/CrazyEnchantments) AutoSmelt
- [AdvancedEnchantments](https://www.spigotmc.org/resources/1-17-1-21-4-%E2%AD%95-advancedenchantments-%E2%AD%90-500-custom-enchants-%E2%AD%90create-custom-enchantments-%E2%9C%85.43058/) - 3x3 mining, community tested

# VeinMiner

[Plugin page](https://www.spigotmc.org/resources/veinminer.12038/)

Tested, fully compatible.

# CubCustomDrops

[Plugin page](https://www.spigotmc.org/resources/custom-drops-1-13-1-16-easy-to-use-hard-not-to-want.71153/)

Mostly compatible with the exception of cancelling vanilla drops, that feature breaks regeneration altogether. The way to work around this is setting `natural-break: false` in BlockRegen and allowing vanilla drops for the block in CubCustomDrops. This way the vanilla drops don't get dropped, but you still get the custom drops.

# AutoPickup

[Plugin page](https://www.spigotmc.org/resources/autopickup-1-21-support.70157/)

Unfortunately the plugin duplicates drops and there isn't much that could be done from the side of BlockRegen.
