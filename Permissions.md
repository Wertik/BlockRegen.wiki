There are permissions that limit who can break in which region, what block or a specific preset.

By default, players can break anything. Not having the required permission results in an error message being displayed. You can turn this off by deleting the message in `Messages.yml`.

In order to allow or disallow all presets, blocks or regions you can use a wildcard instead of name. That is `blockregen.preset.*`, `blockregen.block.*`, `blockregen.region.*`.

`blockregen.preset.<name>` \
where `<name>` should be the name of the preset. This permission limits which presets the player can break.

`blockregen.block.<block type>` \
where `<block type>` should be a type of block. This limits which block types a player can break.

`blockregen.region.<name>` \
where `<name>` should be the name of a region. This limits in which regions the player can break. This has no effect on worlds.
