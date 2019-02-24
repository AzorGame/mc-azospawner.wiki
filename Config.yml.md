# The Configuration File
You can change almost everything here.
The _path_ shows you, where to find the setting inside the config.yml file.  
## Color Codes
You can use **Color Codes** everywhere. Just look at this [Official Minecraft Gamepedia](https://minecraft.gamepedia.com/Formatting_codes) page for reference.  
Instead of using `§b` you need to use `&b`. Just replace this character. 
## Prefix  
**Path:** `prefix`  
You can change the whole plugin prefix, which is used by every message, which is sent by AzoSpawner.  
Just one important tipp: The end of your prefix should look like this: ` &r`. There should be one space and a `&r` code, so your colorcodes get resetted for the other messages.

## Spawner
You can change the item of the Spawner. Currently you can only change the color of the spawner type. You can change the color at the path `spawner.color`. The default value is `&3`.   

### Spawner GUI (v1.0.3)
The **general path to this settings is** `spawner.gui.*`. You can change the GUI, which appears after right-clicking a spawner. All following settings can be found at this path.  
* **Title of the GUI**  
**Path:** `name`  
**Default value:** `&eSpawner&cGUI`  

* **Displayname of the Spawneggs**  
**Path:** `item.egg.name`  
**Default value:** `&e%type%`
**Placeholders:** `%type%` : The Type of the spawnable Mob, which the player can choose.  

* **Lore of the Spawneggs**  
**Path:** `item.egg.meta`  
**Default value:**  
```yaml
        meta:
        - '&3Change the spawning mob'
        - '&3of this spawner.'
```  
**Example SpawnerGUI Settings**  
```yaml
spawner:
  gui:
    name: '&eSpawner&cGUI'
    item:
      egg:
        name: '&e%type%'
        meta:
        - '&3Change the spawning mob'
        - '&3of this spawner.'
```
# Messages
## Messages - Spawnerinteraction (v1.0.3)  
* **Path:** `spawner.message.changeSpawner`  
**Description:** Shown to a player, after he changed the type of a spawner.  
**Default:** `&7You successfully changed the spawnertype from &b%oldType% &7to &b%newType%&7.`  
**Placeholder:**  
  * `%oldType%`: Previous mob spawned by the spawner.   
  * `%newType%`: New mob spawned by the spawner. 

## Messages - Commands
**General path:** `command.message.*`. Replace the `*` with the specific path for the message below:  
### Specific Messages  
* **Path:** `playerOffline`  
**Description:** Shown when the player, who is needed for a command to be executed, is offline.  
**Default:** `&7The player &b%player% &7is offline.`  
**Placeholder:**  
  * `%player%`: Playername of the offline player. 
 
* **Path:** `noPlayer`  
**Description:** Shown in the console, when a player is required for a command.  
**Default:** `Only players can perform this command.`  

* **Path:** `noPermission`  
**Description:** Shown to the player, if does not have enought permissions to execute this command.  
**Default:** `&7You don't have enought permissions for the command &b/%command%&7.`  
**Placeholder:**  
  * `%command%`: Name of the used command.  

* **Path:** `wrongCommandUsage`  
**Description:** Shown to the player, if he used a wrong command syntax.  
**Default:** `&7You used the command &b/%command% &7the wrong way. Just try something similar to &b/%usage%&7.`  
**Placeholder:**  
  * `%command%`: Name of the used command.  
  * `%usage%`: The syntax of the command.  

* **Path:** `noNumber`  
**Description:** Shown to the player, if he did not use a number as command argument, when required.  
**Default:** `&7Please enter a valid number instead of &b%wrongArgument%&7.`  
**Placeholder:**  
  * `%wrongArgument%`: The argument, which needs to be a valid number.  

* **Path:** `giveSpawner`  
**Description:** Shown to the player, if successfully recieved a spawner by using the command `/givespawner`.  
**Default:** `&7You recived &b%amount% &7spawner(s), which spawns &b%type%&7.`  
**Placeholder:**  
  * `%amount%`: The amount of given spawners.  
  * `%type%`: The type of the mobs which spawns near the spawner.  

* **Path:** `giveSpawnerOther` (v1.0.2)  
**Description:** Shown to the player, if another player successfully recieved a spawner by using the command `/givespawner type amount player`.  
**Default:** `&7You gave &b%target%&7 &b%amount% &b%type% &7spawner(s).`  
**Placeholder:**  
  * `%amount%`: The amount of given spawners.  
  * `%type%`: The type of the mobs which spawns near the spawner.    
  * `%target%`: The player who recieves the spawner(s).  

* **Path:** `noEntityType`  
**Description:** Shown to the player, if he did not use a valid entity name as command argument.  
**Default:** `&7Please enter a valid entitytype instead of &b%wrongType%&7.`  
**Placeholder:**  
  * `%wrongType%`: The value of the invalid argument.  

* **Path:** `givePickaxe`  
**Description:** Shown to the player, if he successfully recived the spawner_pickaxe.  
**Default:** `&7You recived the &bSpawner Pickaxe&7.`  

* **Path:** `givePickaxeOther`  
**Description:** Shown to the player, if another player recived the spawner_pickaxe.  
**Default:** `&7The player &b%target%&7 recived the &bSpawner Pickaxe&7.`  
**Placeholder:**  
  * `%target%`: The displayname of the targeted player.    

* **Path:** `killMobs` (v1.0.3)  
**Description:** Shown to the commandsender, after the execution of the command `killmobs`.  
**Default:** `&b%amount%&7 Mobs have been killed in the world &b%world%&7.`  
**Placeholder:**  
  * `%amount%`: The amount of the killed entities.
  * `%world%`: The targeted world of the command.    

* **Path:** `noWorld` (v1.0.3)  
**Description:** Shown to the commandsender, after the execution of the command `killmobs`.  
**Default:** `&7The world &b%world%&7 is no loaded world. Make sure the name is valid.`  
**Placeholder:**  
  * `%world%`: The world, which could not be found by the server.

## Messages - Crafting
**General path:** `crafting.message.*`. Replace the `*` with the specific path for the message below:  
### Specific Messages  
* **Path:** `noPermission` (v1.0.1)  
**Description:** Shown when the player tries to craft a item from AzoSpawner without having enought permissions.  
**Default:** `&7You do not have enought permissions to craft &b%item%&7.`  
**Placeholder:**  
  * `%item%`: Displayname of the item.  
So please keep in mind if your item has color codes, this will overwrite those color codes, which you specified in this message. 

## Items
### Crafting
**AzoSpawner** uses a custom crafting recipe for the **spawner pickaxe**. You can change almost everything in this version. But in the future you will be able to customize the item even more.  
All recipes are saved in the `config.yml` file at the following path: `crafting.[itemname].recipe.*`  
__You can change the whole recipe!__   
There are 3 paths, where you can set the **rows** of the crafting recipe.  
* `firstrow`: `NNN`
* `secondrow`: `_O_`
* `thirdrow`: `_O_`
Do __not use__ more than __3__ letters each row. Use __exacly__ 3 letters each row. If you do not want an item at a specific position use a `_`. Like in the default configuration shown above. You can use any letter like `a,b,c...z, A,B,C...Z, ...` But keep in mind, that this whole system is case __sensitive__.  
In order to work like you wish, you need to asign those letters you have choosen in this three rows to a minecraft item material. You can find all available values on the [Spigot Documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).  
You can asign those values in the next lines of the `config.yml` file. Just use the specific paths. You need to make your own path for each letter you used. The path must look similar to this: `crafting.[itemname].recipe.values.*`. You need to replace the `*` value with your actuall letter. So for example `crafting.[itemname].recipe.values.N`.  
In the example of the __Spawner Pickaxe__ above, our `config.yml` should look like this for the recipe:  
```yaml
crafting:
  pickaxe:
    recipe:
      firstrow: NNN
      secondrow: _O_
      thirdrow: _O_
      values:
        N: NETHER_STAR
        O: OBSIDIAN
```
### Displayname of the item
You can change the name of an item at the following path: `crafting.[itemname].itemName`
### Item Material (v1.0.1)
You can change the Item Material.  
You can set it to any material you like, there is just one condition, which must be true. The Material must be something, which can take damage (loses durabillity), for example pickaxes, shovels, ... .  
The path is: `crafting.[itemname].itemMaterial`.  
You can see a list of materials [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). Keep in mind, that only a few of them are usable for you.    
If you misspelled a material or the material does not exists or the item does not have any durabillity, there will be some errors and the plugin will not work properly.
### Durability (v1.0.1)
You can not set the durability directly by a value. But you can set the damage taken by this item.  
So you can set the value of `crafting.[itemname].damage` to a specific value. Just keep in mind, that the value is not greater than the actuall durabillity of the item material, you can also choose.  
**Tipp:** You can use the shortcut `F3` + `h` in minecraft to enable advanced tooltips. If you hover over your items in your inventory you can see a **durability** information now. Do not set the value of the damage greater than this value.  
If you want to **disable** the damage, just set the value to `0`.  
If you want to make the item **unbreakable** just set the value to `-1`.
### Lore of the item
You can change the lore of an item at the following path: `crafting.[itemname].itemLore`  
It is **important** that you use a list here. Do not just use a single line next to the path.  
For example **do not** use this:  
```yaml
crafting:
  pickaxe:
    itemLore: '&bGreat item'
```
It should look something like this:  
```yaml
crafting:
  pickaxe:
    itemLore: 
    - One line
    - '&6Another line'
    - '&6Let s keep going'
    - '&7Maybe we should end here'
```
If you don't want a lore, you can simple set the `itemLore` to `[]`.  
```yaml
crafting:
  pickaxe:
    itemLore: []
```
### Items by AzoSpawner
* __Spawner Pickaxe__  
__Description:__ This item is used to mine the spawners. The spawners won't be destroyed after mining them. They will drop like normal items.  
__Default Configuration:__
```yaml
  pickaxe:
    itemName: '&cSpawnerPick'
    itemMaterial: GOLDEN_PICKAXE
    itemLore:
    - '&7&m                         '
    - '&6You can destroy Spawners'
    - '&6by using this pickaxe.'
    - '&7&m                         '
    damage: 30
    recipe:
      firstrow: NNN
      secondrow: _O_
      thirdrow: _O_
      values:
        N: NETHER_STAR
        O: OBSIDIAN
```