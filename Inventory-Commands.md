*PDM* provides many options to deal with the player's inventory.  
Moreover, all commands listed can also be used on __offline__ Players!

# Inventory Paths
*PDM* tries to have any and all inventories accessible if need be. To achieve this, *PDM* implements a system of `Inventory paths`.  
These are paths determined by the `NBT` structure of the player. Creating paths might be overwhelming at first, that's why *PDM* provide 3 common `Inventory paths`:
- `inv` - The main inventory of the player
- `ec` - The ender chest of the player
- `baubles` - The [baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) inventory used in many modpacks  

To add your own custom `Inventory paths`, view the [config.yml](https://github.com/Conorsmine/PlayerDataManipulator/blob/master/src/main/resources/config.yml) under the section "inventory_paths".

# Commands
## Open
__Usability__: ![](https://badgen.net/badge/Usable/Player/yellow)  
__Full command__: `/pdm open <target> <inventoryPath>`  
__Permission__: `pdm.inv.open`  
This command opens an inventory editor in-game. Any changes made to the opened inventory will be applied to the player.  
This editor does not update if the player should pick something up while it's opened!  
![](https://github.com/Conorsmine/PlayerDataManipulator/blob/master/Images/inv_open_example.png)  
The Barrier block items are an indicator that something is wrong with this item. Either it has malformed `NBT` data or it's not a valid `material`.  
Hovering over these items will provide some basic information, similar to the [`list`](#list) command. To get more information about the item, use the [`info`](#info) command.

## Clear
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm clear <target> <inventoryPath>`  
__Permission__: `pdm.inv.clear`  
This command clears the whole inventory of the player specified. This should only be used as a last resort!

## Remove
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm remove <target> <inventoryPath> <slot>`  
__Permission__: `pdm.inv.remove`  
This command removes the item at the specified slot.  

## List
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm list <target> <inventoryPath>`  
__Permission__: `pdm.inv.list`  
This command provides a list of all the items and very basic information about them. It is intended to quickly check for any problematic items.  

## Info
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm remove <target> <inventoryPath> <slot>`  
__Permission__: `pdm.inv.info`  
This command provides more information about an item and provides the whole `NBT` of the item.

## Store
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm store <target> <inventoryPath> <slot>`  
__Permission__: `pdm.inv.store`  
This command stores the `NBT` of the item at the specified slot into an external file. This file can then either be manipulated manually or used as a form of backup.  
Best use this command with [`addStore`](#add-store).

## Add
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm add <target> <inventoryPath> <itemID> [data] [count]`  
__Permission__: `pdm.inv.add`  
This command functions much like the vanilla `/give` command; However you can add an item to a specific inventory.  
`data` and `count` are optional arguments; `data` will default to `0` and `count` defaults to `1`.  

## Add NBT
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm addNBT <target> <inventoryPath> <itemNBT>`  
__Permission__: `pdm.inv.addnbt`  
This command provides the option to add an item to the player's inventory and for you to write the NBT of the item yourself.  
E.g. of an `itemNBT` value: `{id:"minecraft:stone",Count:5,Damage:0}`  
The `itemNBT` has to have at least the following tags:
- `id` - item id of the item you want to add
- `Damage` - The durability of the item
- `Count` - The amount of the item

## Add Store
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm addStore <target> <inventoryPath> <iremStore>`  
__Permission__: `pdm.inv.addstore`  
This command will add a [stored](#store) item to the player's inventory.

## Search
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm search <itemID> [data]`  
__Permission__: `pdm.inv.search`  
This command will search in all inventories of all players for items matching the `itemID`.  
If a `data` value is specified, it will also try to match that.  
The command then returns a list of players and `inventory paths` that contain the specified item.