# Sample Configurations
Here is a collection of sample configurations made by different users of the plugin.  
If you want to know exaclty, how this file works, go to this wiki page about the [config.yml](https://github.com/Azorimor/mc-azospawner/wiki/Config.yml) file.
## Default (auto generated)  
```yaml
prefix: '&7[&cAzo&bSpawner&7] &r'
spawner:
  color: '&e'
  gui:
    name: '&eSpawner&cGUI'
    item:
      egg:
        name: '&e%type%'
        meta:
        - '&3Change the spawning mob'
        - '&3of this spawner.'
  message:
    changeSpawner: '&7You successfully changed the spawnertype from &b%oldType% &7to
      &b%newType%&7.'
command:
  message:
    noPlayer: Only players can perform this command.
    noPermission: '&7You don''t have enought permissions for the command &b/%command%&7.'
    wrongCommandUsage: '&7You used the command &b/%command% &7the wrong way. Just
      try something similar to &b/%usage%&7.'
    noNumber: '&7Please enter a valid number instead of &b%wrongArgument%&7.'
    giveSpawner: '&7You recived &b%amount% &7spawner(s), which spawns &b%type%&7.'
    giveSpawnerOther: '&7You gave &b%target%&7 &b%amount% &b%type% &7spawner(s).'
    noEntityType: '&7Please enter a valid entitytype instead of &b%wrongType%&7.'
    playerOffline: '&7The player &b%player% &7is offline.'
    givePickaxe: '&7You recived the &bSpawner Pickaxe&7.'
    givePickaxeOther: '&7The player &b%target%&7 recived the &bSpawner Pickaxe&7.'
    killMobs: '&b%amount%&7 Mobs have been killed in the world &b%world%&7.'
    noWorld: '&7The world &b%world%&7 is no loaded world. Make sure the name is valid.'
crafting:
  message:
    noPermission: '&7Du hast nicht genügend Rechte, um &b%item%&7 herstellen zu können.'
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
## German version of Default
```yaml
prefix: '&7[&cAzo&bSpawner&7] &r'
spawner:
  color: '&3'
  gui:
    name: '&eSpawner&cGUI'
    item:
      egg:
        name: '&e%type%'
        meta:
        - '&3Ändere den Mob, der von'
        - '&3diesem Spawner erzeugt wird.'
  message:
    changeSpawner: '&7Du hast den Spawnertyp erfolgreich von &b%oldType% &7zu &b%newType%&7 geändert.'
command:
  message:
    noPlayer: Nur Spieler können diesen Befehl ausführen.
    noPermission: '&7Du hast nicht genügend Rechte für den Befehl &b/%command%&7.'
    wrongCommandUsage: '&7Du hast den Befehl &b/%command% &7falsch verwendet. Versuche &b/%usage%&7.'
    noNumber: '&7Bitte gib anstatt &b%wrongArgument%&7 eine gültige Zahl ein.'
    giveSpawner: '&7Du hast &b%amount% &7Spawner erhalten, der &b%type%&7 erscheinen lässt.'
    giveSpawnerOther: '&7Du hast &b%target%&7 &b%amount% &b%type% &7Spawner gegeben.'
    noEntityType: '&7Bitte gib einen gültigen EntityTyp anstelle von &b%wrongType%&7 an.'
    playerOffline: '&7Der Spieler &b%player% &7ist nicht mehr online.'
    givePickaxe: '&7Du hast die &bSpawner Pickaxe&7 erhalten.'
    givePickaxeOther: '&7Der Spieler &b%target%&7 hat die &bSpawner Pickaxe&7 erhalten.'
    killMobs: '&b%amount%&7 Mobs wurden in der Werlt &b%world%&7 entfernt.'
    noWorld: '&7Die Welt &b%world%&7 ist keine geladene Welt. Sie wird vom Server nicht erkannt. Achte gegebenenfalls auf die Schreibweise.'
crafting:
  message:
    noPermission: '&7Du hast nicht genügend Rechte, um &b%item%&7 herstellen zu können.'
  pickaxe:
    itemName: SpawnerPick
    itemMaterial: GOLDEN_PICKAXE
    itemLore:
    - '&7&m                         '
    - '&6Du kannst Spawner abbauen,'
    - '&6ohne sie zu zerstören,'
    - '&6wenn du diese Spitzhacke verwendest.'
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