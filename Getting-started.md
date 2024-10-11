# Presets

A "preset" is a section in `Blocklist.yml` describing how a block should be treated when broken - its drops, what it gets replaced with, what it regenerates into, etc.

It could look something like this:
```yml
mine_diamond:
  target-material: DIAMOND_ORE
  replace-block: STONE
  drop-item:
    special_diamond:
      amount: 1-3
      type: DIAMOND
```

These presets can be later assigned to regeneration regions.

More about presets [here](https://github.com/Wertik/BlockRegen/wiki/Presets).

# Regions

A region is an area in which blocks are regenerated according to presets. They are enabled through the `Use-Regions` option in `Settings.yml`. Otherwise blocks are regenerated in whole worlds according to the `Worlds-Enabled` list.

More on how to create and configure regions [here](https://github.com/Wertik/BlockRegen/wiki/Regions).