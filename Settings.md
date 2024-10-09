Information about options in `Settings.yml`. Note that not all options are described, as they seem straight-forward. If you think any of them should be added, raise an issue.

### Use-Regions

Enables regions instead of per-world regeneration.

If set to true, it is possible to create regions are regenerate blocks only within them. See how they work [here](https://github.com/Wertik/BlockRegen/wiki/Regions).
if set to false, blocks are regenerated according to presets throughout all the worlds listed in the `Worlds-Enabled` option.

### Towny-Support, GriefPrevention-Support, WorldGuard-Support, Residence-Support

All of these options turn on support for the respective plugins. It is important to note that the support means that BlockRegen will **respect** these plugins' protection, **not bypass it**. BlockRegen is not a protection plugin and you should configure these to allow it to function properly.