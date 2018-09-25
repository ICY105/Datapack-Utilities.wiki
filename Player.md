### Actions

The player will receive these tags respectively:

`du_sneaking`: whenever the player is sneaking.

`du_jumping`: whenever the player jumps.

`du_moving`: whenever the player is currently moving.

### Unique Player Ids:

Every player has a unique scoreboard id on the objective `du_uuid`.

### /damage (kinda)

Damages a players by a specific amount. Can set to use or ignore armor.

`/function du:player/add_damage`

in_0 du_data: How much damage to add, to 1 decimal place (200 is 10 hearts).

in_1 du_data: Set to 1 to ignore armor.

### Biome Detection

Players will have a tag `du_<biome>`, where the biome is the string id of the biome. Note that some technical biomes (such as jungle_hills) have been reduced to their primary biome (in this example, jungle). See source code for more details.