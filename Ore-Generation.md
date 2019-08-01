Here is example code for registering an ore. Copy/paste this for each ore you want to generate. These commands should be run from the `#du:post_init` function tag to ensure it runs after DU has set up the ore registry system.

```
## Tell DU to enable world gen (you only need this command once).
scoreboard players set worldgen du_data 1

## All of these scores need to be set within the specified ranges.

#min Y elevation [1,255]
scoreboard players set in_0 du_data 1
#max Y elevation [1,255] (needs to be equal or larger than min y elevation)
scoreboard players set in_1 du_data 64
#min number of veins [1,32]
scoreboard players set in_2 du_data 8
#max number of veins [1,32] (needs to be equal or larger than min veins)
scoreboard players set in_3 du_data 8
#min ores per vein [1,16]
scoreboard players set in_4 du_data 2
#max ores per vein [1,16] (needs to be equal or larger than min ores)
scoreboard players set in_5 du_data 4
#Dimension id [-1,1]
scoreboard players set in_6 du_data 0

#Call Registry Function
function du:world/registry/register_ore
#Save returned registry ID. This function returns -1 if registering failed.
scoreboard players operation <my_ore_id> <obj> = out_0 du_data

#Modify registry entry with Biome list, if needed. Supports up to 24 biome IDs.
#If you do not need to whitelist/blacklist biomes, delete this line.
execute if score <my_ore_id> <obj> matches 1.. run data modify block -29999999 0 1600 RecordItem.tag.du.ore_reg_<dimension>[0] merge value {biomes:[0,1,2,3],isBlacklist:0b}
After registering the ore (which DU uses to figure out where to generate the ore), you need to tell DU what to generate. Add a function to function tag #du:world/ore_gen_<dimension>. Then, when the score in_0 du_data equals the saved reg ID for the custom ore, spawn the ore. Example: execute if score <my_ore_id> <obj> = in_0 du_data run setblock ~ ~ ~ obsidian.
```

After registering the structure, add a function to function tag `#du:world/ore_gen_<dimension>`. Then, when the score `in_0 du_data` equals the saved reg ID for the custom ore, spawn the ore. Example: `execute if score <my_ore_id> <obj> = in_0 du_data run setblock ~ ~ ~ <custom ore>.`