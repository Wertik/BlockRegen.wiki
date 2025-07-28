Information about options in `Settings.yml`. Note that not all options are described, as they seem straight-forward. If you think any of them should be added, raise an issue.

### Debug-Enabled

Enable debug logging in the console. If you cannot figure out why something doesn't work, this might give you a better insight into what the plugin is doing and resolve it.

### Ignore-Unknown-Materials

Hide exceptions about materials not being supported by the plugin.

### Use-Regions

Enables regions instead of per-world regeneration.

If set to true, it is possible to create regions are regenerate blocks only within them. See how they work [here](https://github.com/Wertik/BlockRegen/wiki/Regions).
if set to false, blocks are regenerated according to presets throughout all the worlds listed in the `Worlds-Enabled` option.

### Disable-Other-Break

Don't allow players to break blocks outside those configured for regeneration.

Setting this to true protects all other blocks from being broken. No other protection is provided.
Setting this to false allows the players to break any other block freely.

### Worlds-Enabled

List of worlds in which regeneration should take place. Respected only when Use-Regions is set to false.

### Bypass-In-Creative

When set to true, players in creative game-mode will bypass regeneration and protection.
When a regenerating block is broken (aka the replace-block), the process is cancelled, and it doesn't regenerate.

### Jobs-Rewards

Enable Jobs rewards.
This triggers a manual Jobs xp and money addition, if you're getting that doubled, disable here.

The option doesn't seem to do anything anymore but is kept in case someone finds it effective.

### Towny-Support, GriefPrevention-Support, WorldGuard-Support, Residence-Support

All of these options turn on support for the respective plugins. It is important to note that the support means that BlockRegen will **respect** these plugins' protection, **not bypass it**. BlockRegen is not a protection plugin and you should configure these to allow it to function properly.