Datapack Utils cannot recognize custom biomes on its own. If you wish white/black list an ore or structure with a custom biome, do the following:

1. Extend the function tag `#du:generation/custom_biomes`
2. In this function, run this command: `execute if <biome> run data merge storage du:temp {output:"<biome id>"}`