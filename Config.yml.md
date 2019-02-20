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
## Messages
**General path:** `command.message.*`.
### Specific Messages
* **Path:** `noPlayer`  
**Description:** Shown when the player, who is needed for a command to be executed, is offline.  
**Placeholder:**  
`%player%`-> Playername of the offline player.
* **Path:** `noPermission` 