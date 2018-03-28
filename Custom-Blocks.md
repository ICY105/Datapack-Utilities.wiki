### Player Heads
Create a `du` datapack directory and add the function tag `du:place_head` with any functions you want to execute. This function tag is executed at any player head the person places. From there, you can test for the player head's owner id, and create a custom block appropriately.

### Custom Items
Give the item the nbt tags `du_click_detect:1b` (or 2), and `du_block_id:#` where # is a unique non-zero integer. Best to pick something random to avoid conflicts. Then, create a `du` datapack directory and add the function tag `du:place_custom_block` with any functions you want to execute. These are executed as an entity that has its score `du_data` set to the unique block id of the item used, so you can test the entity's score and create the custom block appropriately.