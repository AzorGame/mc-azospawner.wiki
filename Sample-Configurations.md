# Sample Configurations
Here is a collection of sample configurations made by different users of the plugin.  
If you want to know exaclty, how this file works, go to this wiki page about the [config.yml](https://github.com/Azorimor/mc-azospawner/wiki/Config.yml) file.
## Default (auto generated)  
```yaml
prefix: '&7[&cAzo&bSpawner&7] &r'
spawner:
  color: '&3'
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