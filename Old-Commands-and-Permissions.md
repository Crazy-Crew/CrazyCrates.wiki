# Wiki is migrating to https://docs.crazycrew.us/crazycrates/home
## Commands:

Command|Permission|Description
---|---|---
`/key`|`crazycrates.access`|Check the number of keys you have.
`/key [player]`|`crazycrates.admin`|Check the number of keys a player has.
`/cc`|`crazycrates.menu`|Opens the primary crate menu.
`/cc help`|`crazycrates.access`|Shows all CrazyCrate commands.
`/cc additem <crate> <prize>`|`crazycrates.admin`|Add items in-game to a prize in a crate.
`/cc admin`|`crazycrates.admin`|Opens the Admin Keys GUI.
`/cc preview <crate> [player]`|`crazycrates.preview`|Opens the preview of a crate for a player.
`/cc list`|`crazycrates.admin`|Displays a list of all crates.
`/cc open <crate>`|`crazycrates.open`|Tries to open a crate for the player if they have a key.
`/cc open <crate> [player]`|`crazycrates.open.other`|Tries to open a crate for a player if they have a key.
`/cc forceopen <crate> [player]`|`crazycrates.admin`|Opens a crate for a player for free.
`/cc tp <location>`|`crazycrates.admin`|Teleport to a crate.
`/cc give <Physical/Virtual> <crate> [amount] [player]`|`crazycrates.admin`|Give a key(s) to a player to use on a crate.
`/cc giveall <Physical/Virtual> <crate> [amount]`|`crazycrates.admin`|Gives all online players keys to use on a crate.
`/cc take <Physical/Virtual> <crate> [amount] [player]`|`crazycrates.admin`|Allows you to take keys from a player.
`/cc transfer <crate> <player> <amount>`|`crazycrates.transfer`|Allows players to send virtual keys to another player.
`/cc set <crate>`|`crazycrates.admin`|Set a block you are looking at as the specified crate.
`/cc set menu`|`crazycrates.admin`|Set the block you are looking at to open the primary (/cc) crate menu.
`/cc reload`|`crazycrates.admin`|Reloads the configuration and data files.
`/cc convert`|`crazycrates.admin`|Tries to convert supported plugin's crate files into crazy crate's crate files.
`/cc set1/set2`|`crazycrates.admin`|Set position #1 or #2 for when making a new schematic for quadcrates. **1.13+ only**
`/cc save <schematic file name>`|`crazycrates.admin`|Save the new schematic file to the schematics folder. **1.13+ only**