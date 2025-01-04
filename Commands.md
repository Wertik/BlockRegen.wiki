_\*_ Permission `blockregen.admin` allows all of the command permissions.

# General

| Command | Description | Permission |
| -- | -- | -- |
| /blockregen reload | Reload the plugin. | `blockregen.admin` |
| /blockregen debug | Receive debug messages in chat. | `blockregen.debug` |
| /blockregen bypass | Turn on bypass. This allows you to break blocks without regeneration. | `blockregen.bypass` |
| /blockregen check | After turning this on and clicking a block you will receive the correct name to use in configuration. | `blockregen.check` |
| /blockregen tools | Receive configuration tools into your inventory | `blockregen.tools` |
| /blockregen regen (-p <preset>) (-r <region>) (-w <world>) | Regenerate blocks that correspond to supplied flags. | `blockregen.regen` |
| /blockregen stats | Shows currently regenerating blocks. | `blockregen.admin` |

# Regions

| Command | Description | Permission |
| -- | -- | -- |
| /blockregen regions | List regions | `blockregen.region` |
| /blockregen region set <region> | Create a region from your selection. | `blockregen.region` |
| /blockregen region all <region> | Switch the region using all presets. | `blockregen.region` |
| /blockregen region add <region> <preset> | Add a preset to a region. | `blockregen.region` |
| /blockregen region remove <region> <preset> | Remove a preset from a region | `blockregen.region` |
| /blockregen region clear <region> | Clear all presets from a region. | `blockregen.region` |
| /blockregen region copy <region-from> <region-to> | Copy presets from a region to another one. | `blockregen.region` |
| /blockregen region delete <region> | Delete a region. | `blockregen.region` |

# Events

| Command | Description | Permission |
| -- | -- | -- |
| /blockregen events | List events and their status. | `blockregen.events` |
| /blockregen events activate <event> | Activate an event. | `blockregen.events` |
| /blockregen events deactivate <event> | De-activate an event. | `blockregen.events` |
