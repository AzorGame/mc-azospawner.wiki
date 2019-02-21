# Sample Configurations
Here is a collection of sample configurations made by different users of the plugin.  
If you want to know exaclty, how this file works, go to this wiki page about the [config.yml](https://github.com/Azorimor/mc-azospawner/wiki/Config.yml) file.
## Default (auto generated)  
```yaml
prefix: '&7[&cAzo&bSpawner&7] &r'
command:
  message:
    noPlayer: Only players can perform this command.
    noPermission: '&7You don''t have enought permissions for the command &b/%command%&7.'
    wrongCommandUsage: '&7You used the command &b/%command% &7the wrong way. Just
      try something similar to &b/%usage%&7.'
    noNumber: '&7Please enter a valid number instead of &b%wrongArgument%&7.'
    giveSpawner: '&7You recived &b%amount% &7spawner(s), which spawns &b%type%&7.'
    noEntityType: '&7Please enter a valid entitytype instead of &b%wrongType%&7.'
    playerOffline: '&7The player &b%player% &7is offline.'
    givePickaxe: '&7You recived the &bSpawner Pickaxe&7.'
    givePickaxeOther: '&7The player &b%target%&7 recived the &bSpawner Pickaxe&7.'
crafting:
  pickaxe:
    itemName: SpawnerPick
    itemLore:
    - '&7--------------------'
    - '&6You can destroy Spawners'
    - '&6by using this pickaxe.'
    - '&7--------------------'
    recipe:
      firstrow: NNN
      secondrow: _O_
      thirdrow: _O_
      values:
        N: NETHER_STAR
        O: OBSIDIAN

```
