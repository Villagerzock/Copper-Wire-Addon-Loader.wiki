# Create your Own Copper Wiring Addon!
## Registering
To Register your own Addon you'll have to create a function and name it how ever you want. I recommend calling it something like register.mcfunction.
because of Minecrafts Datapack Limitations right now this is now just for visuals:
`tellraw @a "- Your Addons Name"`
if you have done that you will have to register your register.mcfunction or however you called it in the function tag #copperwireaddon:register_addon.
Please dont do `replace:true` because that would delete all additional Addons.

## Loading
theres another function tag called `#copperwireaddon:enabled` this is the same as `#minecraft:load` but it is called after `#copperwireaddon:register_addon` and is used to register things like custom blocks etc. the big difference is its ran after the addon loader got loaded so here you can do everything without running into errors because thing from my data pack dont exist yet

## Events
### WORK IN PROGRESS
Work in Progress mean some of this cant be used yet but will come in Future Versions(Expected: 3.0.1)
Events are essentially function tags that will run on special Occasions
### On Player Joined Event
**`Macros: playername`**
**`Ran As: Player who Joined`**
**`Ran At: Position of Player`**

What Should you do? Not Implemented Yet
### Register Item
`Macros: None`
`Ran As: Player who ran /trigger get_custom_creative_items`
`Ran At Players position`

What Should you do?
`/tellraw @p ["","- Your Addon Name","\n","\n",{"text":"- Your Item Name","color":"gold","clickEvent":{"action":"run_command","value":"function yournamespace:pathtoyouritemgivefunction"},"hoverEvent":{"action":"show_text","contents":[{"translate":"test"},"\n",{"text":"Your Item Lore","color":"dark_purple"},"\n",{"text":"youridentifier","color":"dark_gray"}]}}]`

## Version System
### This one is Easy
Copper Wire Version
***
X.X
***
My Version
***
.X
***
so this Version is 3.0.0
because the Copper Wire Version is 3.0 and my Version is 0 = 
3.0.0