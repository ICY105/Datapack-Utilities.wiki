### Actions

The player will receive these tags respectively:

`du_sneaking`: whenever the player is sneaking.

`du_jumping`: whenever the player jumps.

`du_moving`: whenever the player is currently moving.

### Unique Player Ids:

Every player has a unique scoreboard id on the objective `du_uuid`. This is derived from the player's UUID and is guaranteed to not change.

### /damage (kinda)

Damages a players by a specific amount. Can set to use or ignore armor.

`/function du:player/add_damage`

in_0 du_data: How much damage to add, to 1 decimal place (200 is 10 hearts).

in_1 du_data: Set to 1 to ignore armor.

# 1.13

### Biome Detection

Players will have a tag `du_<biome>`, where the biome is the string id of the biome. Note that some technical biomes (such as jungle_hills) have been reduced to their primary biome (in this example, jungle). See source code for more details.

# 1.14

### Player Data Backup

Can be used to backup data to DU's jukebox. Mostly used for scoreboard data to work around corruption, but any data can be stored. Data is saved every 5 seconds, and loaded when the player connects to the server. To use, extend the functions tags `#du:player/load_data` and `#du:player/save_data`. Use the following commands in the respective functions to save/load data:
```
#Save Data
execute store result block -29999999 0 1600 RecordItem.tag.du.player_data.online[0].<nbt data> <scale> <data type> run scoreboard players get <score> <obj>

#load data
execute store result score <score> <obj> run data get block -29999999 0 1600 RecordItem.tag.du.player_data.online[0].<nbt data>
```