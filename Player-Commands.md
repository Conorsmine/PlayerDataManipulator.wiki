*PDM* provides some commands that can all be used on offline players to get the necessary information.

# Commands
## Where
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm where <target>`  
__Permission__: `pdm.player.where`  
This command retrieves the location of the player and dimension.  
Should the player be in a world not recognised by the server/plugin, it will display `null?` instead.

## Teleport
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm tp <target> <world> <x> <y> <z>`  
__Permission__: `pdm.teleport.position`  
This command teleports the player to the designated location.

## Teleport Here
__Usability__: ![](https://badgen.net/badge/Usable/Player/yellow)  
__Full command__: `/pdm open <target> <inventoryPath>`  
__Permission__: `pdm.teleport.here`  
Teleports the player to the position and world of the command executor. 