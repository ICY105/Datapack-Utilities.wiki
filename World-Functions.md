## Chunk Based Generation
First, run the command `scoreboard players set worldgen du_data 1`. Then, create a `du` datapack directory and add the function tags `du:chunk_gen`, `du:chunk_gen_nether`, or `du:chunk_gen_end` for each dimension respectively. Add any functions you want to execute to these function tags.

The world gen API does not generate anything for you. Instead it runs the provided functions once for each chunk, located at a bottom corner. Based on this location, you can run generation functions. For example, Mechanization places and triggers a structure block at this location to generate custom ores.

The generator runs in a 5x5 chunk area around the player. Therefor, this generator works best for underground or small surface decorations.

## 1.14 Features

### Get Biome ID

`function du:world/get_biome_id` returns the biome ID at the current position on `out_0 du_data`.

### Ore Registry & Generation

Here is example code for registering an ore. Copy/paste this for each ore you want to generate. These commands should be run from the `#du:post_init` function tag to ensure it runs after DU has set up the ore registry system.

```
# Tell DU to enable world gen (you only need this command once).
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
```

After registering the ore (which DU uses to figure out where to generate the ore), you need to tell DU what to generate. Add a function to function tag `#du:world/ore_gen_<dimension>`. Then, when the score `in_0 du_data` equals the saved reg ID for the custom ore, spawn the ore. Example: `execute if score <my_ore_id> <obj> = in_0 du_data run setblock ~ ~ ~ obsidian`.

### Structure Registry & Generation

Here is example code for registering a structure. Copy/paste this for each structureyou want to generate. These commands should be run from the `#du:post_init` function tag to ensure it runs after DU has set up the structure registry system

```
# Tell DU to enable world gen (you only need this command once).
scoreboard players set worldgen du_data 1

## All of these scores need to be set within the specified ranges.

#[0,2]: Size of structure. 0 = small (less than 16x16), 1 = medium (less than 32x32), 2 = large (any other size). This setting affects rarity- small: 1/9 chunks, medium: 1/108 chunks, large: 1/432 chunks.
scoreboard players set in_0 du_data 0
#[1,1000]: Generation weight. When total weight < 1000 for all possible structures, this is the percent chance it will generate. Otherwise it is weight/total weight (Gen chance will always be =< specified weight).
scoreboard players set in_1 du_data 1000
#[0,1]: Ignore placement restrictions. Useful if you want to generate somewhere other than the surface (ie. ocean, under ground, sky, etc.)
scoreboard players set in_2 du_data 0
#[-1,1]: dimension ID
scoreboard players set in_3 du_data 0

#call registry function
function du:world/registry/register_struct
#save returned registry ID
scoreboard players operation <my_struct_id> <obj> = out_0 du_data

#Modify registry entry with Biome list, if needed. Supports up to 24 biome IDs.
#If you do not need to whitelist/blacklist biomes, delete this line.
execute if score <my_struct_id> <obj> matches 1.. run data modify block -29999999 0 1600 RecordItem.tag.du.struct_reg_<dimension>[0] merge value {biomes:[0,1,2,3],isBlacklist:0b}
```

After registering the structure, add a function to function tag `#du:world/struct_gen_<dimension>`. Then, when the score `in_0 du_data` equals the saved reg ID for the custom structure, spawn the structure. Example: `execute if score <my_ore_id> <obj> = in_0 du_data run setblock ~ ~ ~ structure_block{<nbt>}`.