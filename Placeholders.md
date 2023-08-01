# Wiki is migrating to https://docs.crazycrew.us/crazycrates/home
## Random Number Placeholder:
Useable places: Commands option for prizes.

How to use:
` %random%:Minimum-Maximum `

Example:
> ` Commands: `
> 
> ` - 'eco give %player% %random%:10000-100000' `

## 3rd Party Placeholders:

### If you are using HolographicDisplays & placeholders are not working. Try these plugins!

>$\color{#cf8313}\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize   Warning}$<br>
> These are untested and I cannot guarantee these will work. Please try switching to DecentHolograms!

- https://www.spigotmc.org/resources/holographicextension.18461/ » 1.8.8-1.15.2
- https://www.spigotmc.org/resources/holographic-placeholders-holoextension.64535/ » 1.16.5-1.19.3
<br>

_The first table assumes you are using PlaceholderAPI to parse placeholders._

Placeholder|Example|Description
---|---|---
`%crazycrates_<crate>%`|`%crazycrates_galactic%`|Returns the amount of virtual keys a player has.
`%crazycrates_<crate>_physical%`|`%crazycrates_galactic_physical%`|Returns the amount of physical keys a player has in their inventory.
`%crazycrates_<crate>_total%`|`%crazycrates_galactic_total%`|Returns the total amount of virtual AND physical keys a player has.

### [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/11182/) *Only used for [Legacy Versions](https://modrinth.com/plugin/crazycrates/versions?g=1.8.8,1.12.2,1.16.5)*
Placeholder|Example|Description
---|---|---
`{crazycrates_<crate>}`|`{crazycrates_galactic}​`|Returns the amount of virtual keys a player has.
`{crazycrates_<crate>_physical}`|`{crazycrates_galactic_physical}​`|Returns the amount of physical keys a player has in their inventory.
`{crazycrates_<crate>_total}`|`{crazycrates_galactic_total}​`|Returns the total amount of virtual AND physical keys a player has.

*MVdWPlaceholderAPI is needed for the placeholders to work.