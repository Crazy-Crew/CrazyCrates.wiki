## List of all values that can be used in the `Items:` option

### Useful Links:
Material Names:
- 1.12.2-: http://badbones69.com/javadocs/1.12.2/org/bukkit/Material.html
- 1.13+: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

Enchantment Names: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html

Leather/Potion Color Names: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Color.html

Item Flags: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html

Mob Names: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html

### `Item:`
Description: 
This option is used to set the item material and some of the items data.

Usages:
- `Item:<Material>`
- `Item:<Material>:<Durability>`
- `Item:<Material>:<Durability>#<Custom Model Data>`
- `Item:<Material>#<Custom Model Data>`
- `Item:<Leather Armor/Potion>:<Color>`
- `Item:<Leather Armor/Potion>:<Red>,<Green>,<Blue>`

Examples:
```yaml
Items:
  - 'Item:Golden_Apple'
  - 'Item:Diamond_Chestplate:50'
  - 'Item:Diamond_Chestplate:50#32'
  - 'Item:Diamond_Chestplate#32'
  - 'Item:Leather_Chestplate:Blue'
  - 'Item:Leather_Chestplate:0,0,255'
```

1.9-1.12.2 Mob Eggs:
- `Item:<MONSTER_EGG>:<Mob Name>`

Example:
```yaml
Items:
  - 'Item:MONSTER_EGG:Creeper'
```


### `Name:`
Description: 
This option is used to set the name of the item.

Usage:
- `Name:<Name of the item>`

Example:
```yaml
Items:
  - 'Item:Diamond_Sword, Name:&4Sword of lost souls'
```

### `Lore:`
Description: 
This option is used to set the lore on the item. If you wish to add a line split the line with a `,` with no spaces. 

Usage:
- `Lore:<Line 1>,<Line 2>,<Line 3>,<Line 4>,...ect`

Example:
```yaml
Items:
  - 'Item:Diamond_Sword, Lore:&7An old sword once lost in time,&7but has now been found and,&7is eager for battle.'
```

### `Amount:`
Description: 
This option is used to set how many items are in the stack given to the player.

Usage:
- `Amount:<Number of item in stack>`

Example:
```yaml
Items:
  - 'Item:Golden_Apple, Amount:32'
```

### `Player:`
Description: 
This option is used to set the player of a player head item. You can use a few different options for this.

Options:
- Player's Name Usage:
    - `Player:BadBones69`
- Hash/Base64 Usage:
    - `Player:TgNywmetxtDHwXhnrhcIPo675XjJuFpioG9dU7D0RnmBbbQOF82TXaJ3+Y8yhOM3CV+WMqEjx8InGQsZaPk0KadzG6+l6GM+X+e4Gu4yfUKO8b/PVShYJiBd9/GoHJTQdAOsitAsCgTyVbXmo/cc7hg8+PqtEJ+N1OUtjw17PdiYJx00+vX18qOSfCjxUOjxDrOSfGVbb8tz8V68eOjWeMGXo3oQJx76u1D2P6kHozIpbsit3S/qK2U8tQmR5slAhF76swyi8JDiVn1uITrHc7PowK1Ih6jPvB406f+1w0upzFpb/4Wrz3PLczQSAsWEs9YwAqvf5lFl2f1AJlTb9pI8SwZB0wyHqF9llw3w93weKXc1LgMNYyg++Mt2laAYppjolHhshHDizJrXwZUuehB4FH2igwRPdMrsbpj5dICakNKadlrHyGITXYlYzm3Ky8VMNWKr8+5/sc+TzNEj82QusMF0VVK/UamWYaEOXFvgXWBf51FWccoB+UNhCTCc34kIJ7PJI8ki6HZMmBM+aEdBq93crTt/zXFAxvdMga3nIolhEIA1aEyAywYXVkDjLENahMFhOUQPXGFidX1x5SYBOaZiZNX7OOu/b8tPxD1tarn5x0Pc4Zumilmwn643jY8+8/9hbEZUGV5hgY5E8whpsrLnkb5pNC/W3dpQUns=`
- URL Usage:
    - `Player:http://textures.minecraft.net/texture/1ee3126ff2c343da525eef2b93272b9fed36273d0ea08c2616b80009948ad57e`

Examples:
```yaml
Items:
  - 'Item:PLAYER_HEAD, Player:BadBones69'
  - 'Item:PLAYER_HEAD, Player:TgNywmetxtDHwXhnrhcIPo675XjJuFpioG9dU7D0RnmBbbQOF82TXaJ3+Y8yhOM3CV+WMqEjx8InGQsZaPk0KadzG6+l6GM+X+e4Gu4yfUKO8b/PVShYJiBd9/GoHJTQdAOsitAsCgTyVbXmo/cc7hg8+PqtEJ+N1OUtjw17PdiYJx00+vX18qOSfCjxUOjxDrOSfGVbb8tz8V68eOjWeMGXo3oQJx76u1D2P6kHozIpbsit3S/qK2U8tQmR5slAhF76swyi8JDiVn1uITrHc7PowK1Ih6jPvB406f+1w0upzFpb/4Wrz3PLczQSAsWEs9YwAqvf5lFl2f1AJlTb9pI8SwZB0wyHqF9llw3w93weKXc1LgMNYyg++Mt2laAYppjolHhshHDizJrXwZUuehB4FH2igwRPdMrsbpj5dICakNKadlrHyGITXYlYzm3Ky8VMNWKr8+5/sc+TzNEj82QusMF0VVK/UamWYaEOXFvgXWBf51FWccoB+UNhCTCc34kIJ7PJI8ki6HZMmBM+aEdBq93crTt/zXFAxvdMga3nIolhEIA1aEyAywYXVkDjLENahMFhOUQPXGFidX1x5SYBOaZiZNX7OOu/b8tPxD1tarn5x0Pc4Zumilmwn643jY8+8/9hbEZUGV5hgY5E8whpsrLnkb5pNC/W3dpQUns='
  - 'Item:PLAYER_HEAD, Player:http://textures.minecraft.net/texture/1ee3126ff2c343da525eef2b93272b9fed36273d0ea08c2616b80009948ad57e'
```

### `Unbreakable-Item:`
Description:
This option is used to make an item unbreakable.

Usage:
- `Unbreakable-Item:<true/false>`

Example:
```yaml
Items:
  - 'Item:Diamond_Sword, Unbreakable-Item:true'
```

### `Enchantments`
Description:
This option is used to set the enchantments on the item.

Usage:
- `<Enchantment Name>:<Level>`

Example:
```yaml
Items:
  - 'Item:Diamond_Sword, Sharpness:5, Durability:2'
```

### `Item Flags`
Description:
These options are used to add flags to the item.

Usage:
- `<Flag Name>`

Examples:
```yaml
Items:
  - 'Item:Potion:lime, HIDE_POTION_EFFECTS'
  - 'Item:Diamond_Sword, Unbreakable-Item:true, HIDE_UNBREAKABLE'
```

### `Patterns`
Wiki Page: https://github.com/badbones69/Crazy-Crates/wiki/Shields-and-Banners