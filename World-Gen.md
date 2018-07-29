## Chunk Based
First, run the command `scoreboard players set worldgen du_data 1`. Then, create a `du` datapack directory and add the function tags `du:chunk_gen`, `du:chunk_gen_nether`, or `du:chunk_gen_end` for each dimension respectively. Add any functions you want to execute to these function tags.

The world gen API does not generate anything for you. Instead it runs the provided functions once for each chunk, located at a bottom corner. Based on this location, you can run generation functions. For example, Mechanization places and triggers a structure block at this location to generate custom ores.

The generator runs in a 5x5 chunk area around the player. Therefor, this generator works best for underground or small surface decorations.