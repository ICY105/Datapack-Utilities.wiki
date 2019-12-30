First, add your generation function to these tags (where appropriate):
```
du:chunk_gen/overworld
du:chunk_gen/the_nether
du:chunk_gen/the_end
```
DU will run each tag in its respective dimension at the bottom corner of each chunk. How you implement your generation is then up to you.

DU's chunk generation is based on the library [Chunk Scan](https://github.com/misode/ChunkScan) for improved inter-datapack compatibility

### Relevant Code Locations
* [Chunk Gen Tags](https://github.com/ImCoolYeah105/Datapack-Utilities/tree/master/data/du/tags/functions/chunk_gen)
* [Generate Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/world/generation/generate_chunk.mcfunction)