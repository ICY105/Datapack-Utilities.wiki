Currently there is only 1 built-in raytrace method, but more are planned. These are called via function.

#### du:raytrace/start_find_block
Casts to the nearest block. Medium accuracy. If using on a player, execute the function with a ~ ~1.61 ~ offset to cast from the player's eye level.

`in_0 du_data`: max distance. Somewhat arbitrary. 120 is about the reach distance of a player.

out: an entity with the tag `du_found_block`, if a block was located. You can execute any commands you need to run at this entity. Recommended to kill the entity immediately after using it to avoid potential conflicts.