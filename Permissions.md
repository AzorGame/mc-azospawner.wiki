# All permissions used by AzoSpawner
## Commands
* /givespawner [entityType] _amount_ _player_ (v1.0.0 | last edit: v1.0.2)  
`azospawner.command.givespawner`  
* /givepickaxe _player_ (v1.0.0)  
`azospawner.command.givepickaxe`  
* /azospawnerhelp (v1.0.2)  
`azospawner.command.help`  
* /killmobs _worldname_ _entitytype_ (v1.0.3)  
`azospawner.command.killmobs`
## Crafting
* Spawner Pickaxe (v1.0.1)  
`azospawner.crafting.spawnerpickaxe`

## SpawnerGUI (v1.0.3)
In order to **use** the GUI, which opens after right-clicking a spawner, the player needs the permission `azospawner.interact.spawner`. If he does not have this permission, nothing will happen.  
For every entity, which is selectable in this GUI, the players needs another permission. He needs the permission `azospawner.interact.spawner.*` (replace `*` with the actual entitytype) in order to change the type of the spawner to something else.  
So for example give a player the permission `azospawner.interact.spawner` (so he can use the GUI) and the permission `azospawner.interact.spawner.sheep`. This player will be able to change the spawner type to spawn sheeps.  
* Some other examples: `azospawner.interact.spawner.cow` -> Able to change the type to cows.
* Some other examples: `azospawner.interact.spawner.skeleton` -> Able to change the type to skeletons.
* ...


## Administration
* Teammembers (v1.0.2)  
`azospawner.team.member`
* Administrators (v1.0.2)  
`azospawner.team.admin`