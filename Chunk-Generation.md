First, extend the function tag `du:generation/chunk`. DU will run that tag at the bottom corner of each chunk. How you implement your generation is then up to you. Remember to filter by dimension if needed.

DU's chunk generation is based on the library [Chunk Scan](https://github.com/misode/ChunkScan) for improved inter-datapack compatibility.

### Relevant Code Locations
* [Chunk Gen Tags](https://github.com/ImCoolYeah105/Datapack-Utilities/tree/master/data/du/tags/functions/chunk_gen)
* [Generate Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/world/generation/generate_chunk.mcfunction)