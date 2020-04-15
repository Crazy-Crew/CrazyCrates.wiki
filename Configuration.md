## CrazyCrates - Configuration
When you take a peek in `/plugins/CrazyCrates/` you will find a variety of files and folders. In this article we'll be focusing on `config.yml` and what things inside it do!

<details>
<summary><i><b>Default Configuration Without In-depth Description</b></i></summary>

```yml
#List of all the enchantments: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
#List of all the sounds: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
Settings:
  Prefix: '&8[&bCrazyCrates&8]: '
  InventoryName: '&b&lCrazy &4&lCrates'
  InventorySize: 45
  KnockBack: true
  Update-Checker: true
  Physical-Accepts-Virtual-Keys: true #If physical crates can accept virtual keys.
  Virtual-Accepts-Physical-Keys: true #If virtual crates can accept physical keys.
  Give-Virtual-Keys-When-Inventory-Full: false #If the player's inventory is full when given a physical key it will instead give them virtual keys. If false it will drop the keys on the ground.
  Need-Key-Sound: 'ENTITY_VILLAGER_NO' #This sound plays when a player tries to open a crate with no key.
  QuadCrate:
    Timer: 300
  DisabledWorlds:
    - 'world_nether'
  Preview:
    Buttons:
      Menu:
        Item: 'COMPASS'
        Name: '&7&l>> &c&lMenu &7&l<<'
        Lore:
          - '&7Return to the menu.'
      Next:
        Item: 'FEATHER'
        Name: '&6&lNext >>'
        Lore:
          - '&7&lPage: &b%page%'
      Back:
        Item: 'FEATHER'
        Name: '&6&l<< Back'
        Lore:
          - '&7&lPage: &b%page%'
  Filler: #This allows you to quickly fill the GUI with one item.
    Toggle: false #If it fills the GUI with an item.
    Item: 'BLACK_STAINED_GLASS_PANE' #The item you wish to use.
    Name: ' ' #The name of the item.
    Lore: [] #The lore of the item.
  GUI-Customizer: #Place extra items in the GUI. If you wish to not use this, remove all items and set it to GUI-Customizer: {}
    - 'Slot:1, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:2, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:3, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:4, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:5, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:6, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:7, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:8, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:9, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:10, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:18, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:19, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:27, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:28, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:36, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:37, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:45, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:11, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:12, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:13, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:14, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:15, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:16, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:17, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:20, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:22, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:24, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:26, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:29, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:30, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:31, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:32, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:33, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:34, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:35, Item:WHITE_STAINED_GLASS_PANE, Name: '
    - 'Slot:38, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:39, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:40, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:41, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:42, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:43, Item:BLACK_STAINED_GLASS_PANE, Name: '
    - 'Slot:44, Item:BLACK_STAINED_GLASS_PANE, Name: '
```
</details>

<details>
<summary><i><b>Modified Configuration With In-depth Description</b></i></summary>

```yml
Settings:
  # Prefix used when sending messages.
  Prefix: '&8[&bCrazyCrates&8]: '

  # The name of the main crate menu (/cc menu)
  InventoryName: '&b&lCrazy &4&lCrates'

  # The amount of slots in the main crate menu
  InventorySize: 45

  # True: if users don't have a key, it will knock the players back a certain distance
  KnockBack: true

  # True: if the plugin has an update on SpigotMC it will display a 
  Update-Checker: true

  # If physical crates can accept virtual keys.
  Physical-Accepts-Virtual-Keys: true

  # If virtual crates can accept physical keys.
  Virtual-Accepts-Physical-Keys: true

  # True and Full inventory: Give virtual keys instead. False: Drop keys on ground.
  Give-Virtual-Keys-When-Inventory-Full: false

  # This sound plays when a player tries to open a crate with no key.
  Need-Key-Sound: 'ENTITY_VILLAGER_NO'    

  # The longest a player can stay in a QuadCrate before it removes them from it.
  QuadCrate:
    Timer: 300
    
  # Worlds CrazyCrates will not work in.
  DisabledWorlds:
    - 'world_nether'
  
  Preview: # Preview menu settings; only are used if a crate has more then 36 individual prizes.
    Buttons:
      Menu: # Settings for the menu button, button in preview menus for crate contents.
        Item: 'COMPASS'
        Name: '&7&l>> &c&lMenu &7&l<<'
        Lore:
          - '&7Return to the menu.'
      Next: # Settings for the Next button, right button in preview menus for crate contents.
        Item: 'FEATHER'
        Name: '&6&lNext >>'
        Lore:
          - '&7&lPage: &b%page%'
      Back: # Settings for the Back button, left button in preview menus for crate contents.
        Item: 'FEATHER'
        Name: '&6&l<< Back'
        Lore:
          - '&7&lPage: &b%page%'
  Filler: # Quickly fill the /cc GUI with one type of item, then have crates override certain slots
    #If it fills the GUI with an item.
    Toggle: false 

    # Type of item to fill with
    Item: 'BLACK_STAINED_GLASS_PANE' 

    # The name of the filler item. Leave default to not show 'BLACK_STAINED_GLASS_PANE'
    Name: ' ' 
    
    # The lore of the filler item. Typically left blank.
    Lore: [] 

  # Place extra items in the GUI. Set to "GUI-Customizer: {}" to disable.
  GUI-Customizer: 
    - 'Slot:1, Item:BLACK_STAINED_GLASS_PANE, Name: ' 
    - 'Slot:2, Item:BLACK_STAINED_GLASS_PANE, Name: ' 
    - '...' 
    - 'Slot:53, Item:BLACK_STAINED_GLASS_PANE, Name: ' 
    - 'Slot:54, Item:BLACK_STAINED_GLASS_PANE, Name: ' 
```
</details>
<br>
<br>
<div align="center"><a href="https://github.com/badbones69/Crazy-Crates/wiki/Installation">⟵ Previous [Installation]</a> | <a href="https://github.com/badbones69/Crazy-Crates/wiki/Creating New Crates">Next [Creating New Crates] ⟶</a></div>