Here is example code for registering a structure. Copy/paste this for each structure you want to generate. These commands should be run from the `#du:post_init` function tag to ensure it runs after DU has set up the structure registry system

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

After registering the structure, add a function to function tag `#du:world/struct_gen_<dimension>`. Then, when the score `in_0 du_data` equals the saved reg ID for the custom structure, spawn the structure. Example: `execute if score <my_struct_id> <obj> = in_0 du_data run setblock ~ ~ ~ structure_block{<nbt>}.`

Here is example code for registering an ore. Copy/paste this for each ore you want to generate. These commands need to be run from the `#load:post_load` function tag to ensure it runs after DU has set up the ore registry system.

```
## All of these scores need to be set within the specified ranges.

# [0,3]: Size of structure. 0 = tiny (definitely less than 8x8, 4x4 prefered), 1 = small (less than 16x16), 2 = medium (less than 48x48), 3 = large (more than 48x48). This setting guarantees larger structures are more spread out.
scoreboard players set $world.in_0 du_data 1
# [1,1000]: Generation weight. When total weight < 1000 for all possible structures, this is the percent chance it will generate. Otherwise it is weight/total weight (Gen chance will always be <= specified weight).
scoreboard players set $world.in_1 du_data 1
# [0,1]: 1 = Ignore placement restrictions (prevents generation on water, sky, void, side of cliffs, etc). Useful if you want to generate somewhere other than the surface (ie. ocean, under ground, sky, etc.)
scoreboard players set $world.in_2 du_data 1
# [-1,1]: dimension ID
scoreboard players set $world.in_3 du_data 1

# Optional: add this line to adjust biome whitelist/blacklist
data merge storage du:temp {object:{biomes:[#,#,#,...],isBlacklist:0b}}

# Returns -1 if registering ore failed. Otherwise, returns generated structure registry ID.
function du:world/registry/register_struct
# Keep track of this number in a scoreboard value. 
scoreboard players operation <my_struct_id> <obj> = $world.out_0 du_data
```

After registering the structure, add a function to function tag `#du:struct_gen_/<dimension>`. Then, when the score `$world.in_0 du_data` equals the saved reg ID for the custom ore, spawn the structure. Example: `execute if score <my_struct_id> <obj> = $world.in_0 du_data run setblock ~ ~ ~ structure_block{...}.`

Notes on structure generation:
* It is recommend to have the total combined weight of all your structures for a size category equal 1000 (or less if you want them to be rarer).

### Relevant Code Locations
* [Structure Gen Tags](https://github.com/ImCoolYeah105/Datapack-Utilities/tree/master/data/du/tags/functions/struct_gen)
* [Register Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/world/registry/register_struct.mcfunction)