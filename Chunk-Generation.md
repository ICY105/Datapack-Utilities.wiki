First, run the command scoreboard players set worldgen du_data 1. Then, create the function tags `du:chunk_gen`, `du:chunk_gen_nether`, or `du:chunk_gen_end` for each dimension respectively. Add any functions you want to execute to these function tags.

The chunk gen API does not generate anything for you. Instead it runs the provided functions once for each chunk, located at a bottom corner. Based on this location, you can run custom generation functions.

The generator runs in a 9x9 chunk area around the player.