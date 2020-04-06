## Q1. What lines are needed in each prize so it doesn't have to be super big and full of options that I don't use?
![](https://i.imgur.com/9DCHETm.png)

## Q2. The description said there are 10 different crate types but the default has only 4 crates in the Crates folder?
There is a difference between [Crates](https://github.com/badbones69/Crazy-Crates/tree/master/plugin/src/main/resources/Crates1.13-Up) and [Crate Types](https://github.com/badbones69/Crazy-Crates/wiki/Crate-Types). Each crate has its own CrateType: option in the crate's file to pick which one it is.
### Crate:
The crates are the file and control all these options: 
* Prizes
* The [Crate Type](https://github.com/badbones69/Crazy-Crates/wiki/Crate-Types)
* How the key looks
* And more

### Crate Type:
The crate type is only how the crate is displayed to the player.

## Q3. How do I add my custom item to a prize in a crate?
You can use the /cc additem <crate> <prize> command to add any in-game item into a prize. For more information on how this command works please [read here](https://github.com/kicjow/Crazy-Crates/wiki/In-Game-Editor-Information).

## Q4. Can I and how do I add more crates to the plugin?
Adding new crates to the plugin is easy. All you do is make a new yml file in the [Crates Folder](https://github.com/badbones69/Crazy-Crates/tree/master/plugin/src/main/resources/Crates1.13-Up). Make sure to set the name of the file to *{Crate Name}.yml*. Then just go into one of the already made Crate Files, and copy and paste the contents into the new file and edit away at your heart's content.
- 1.12.2- Files: https://github.com/badbones69/Crazy-Crates/tree/master/plugin/src/main/resources/Crates1.12.2-Down
- 1.13+ Files: https://github.com/badbones69/Crazy-Crates/tree/master/plugin/src/main/resources/Crates1.13-Up

## Q5. How does the chance system work on this plugin because it doesn't make much sense to me?
Here is a wiki page I made explaining it: https://github.com/kicjow/Crazy-Crates/wiki/Chance-System

## Q6. Is there a way to right-click a block to open the Crazy Crates menu?
Just set that block to the "Menu" crate.
1. Look at the block.
2. Type /cc set menu
3. Right-click to view the crazy crates menu.

## Q7. When I set a Head as a crate and try and use a physical key it doesn't do anything?
#### Reason:
The issue is the item the key is set to. If you have the key set to an item that can be placed onto a block but that block doesn't allow some items like Trip Wire Hooks, it will cause the right click to do nothing. The issue is because of how Bukkit/Spigot registers the right click of that block. For example, since you can't put a tripwire hook onto ahead it will not tell my plugin that the player right-clicked that block.

#### Fix:
The only thing you can do to fix it at this time is to either to set the key's item to something that will allow the right-click like a feather or set the crate's block to something that will allow the key like a chest.

## Q8. What does the alternative prize option do?
The Alternative prize option is for when a player has already won a prize or already owns that prize.
Example #1: The player already has a tag from DeluxeTags and you don't want them winning it again.
Example #2: The player wins a rank from a crate but already has said rank.
This is where you would want to use an alternative prize to give them something else like coins or tell them better luck next time.
#### 1. User must have a blacklist permission to be given the alternative prize.
This permission can be any permission you want it to be. It could be one from Deluxe Tags to check if the player already has said tag.
#### 2. Add the alternative prize option (Add if missing)
#### 3. Toggle it on and create the alternative prize.
Example of [Alternative Prize](https://github.com/badbones69/Crazy-Crates/blob/688c9b04dc0829d1813e9c0541e5b98435f8d54e/plugin/src/main/resources/Crates1.13-Up/Basic.yml#L119-L141)
#### *Note: If you are OP you will always get the main prize instead of the alternative prize so make sure to deop if testing to get an alternative prize.

## Q9. Holographic Displays placeholder isn't working for key amounts.
#### Reason:
This is due to holographic displays not supporting per player holograms. So the placeholders will not work due to this.

This [extension](https://www.spigotmc.org/resources/holographicextension.18461/) will allow per player holograms however.

## Q10. How do I display heads in my crate?
- 1.12.2 and below
![](https://i.imgur.com/6UeHLr7.png)

- 1.13 and above
![](https://i.imgur.com/rGgSnFx.png)

## Q11. How do I display crates as heads in /cc?
Add the line Player: underneath Item in the top part of the crate file and switch it to the correct item ID.

![](https://i.imgur.com/JmJtuPp.png)

## Q12. The translated text isn't working and showing weird symbols.

The only way we have found to fix this is to add `-Dfile.encoding=UTF8` to the start command for server launch. If you are using a server host then contact them about adding it.

Example: `java -server -Dfile.encoding=UTF8 -Xmx2048M -jar Craftbukkit.jar`

## Q13. Players can't right-click to open crate but OPs can open them just fine.

The issue is from the spawn-protection option in the settings.properties file.
Set the option to 0.
```yaml
spawn-protection=0
```
