Welcome to the Datapack-Utilities wiki!

**Notice**: wiki documentation has not been updated to +2.1 yet (MC 1.15). If you need current information right away, you can get it from the function's header.

Before getting started make sure you are familiar with the following:

* Function tags: Almost every API in DU uses a function tag to make calls

* Scoreboard data: used to pass numerical arguments to function calls

* NBT manipulation: not as common, but used for some API calls like NBT crafting, world gen, and player inventory manipulation

# Important Dependencies

Datapack Utils uses [Lantern Load](https://github.com/LanternMC/Load) to control load order of its dependents. It is _highly_ recommended to use Lantern Load in your datapack if you are using DU as a dependency. Add your datapack's load function to Lantern Load's `post_load.json` function tag.

DU uses the scoreboard `$du.ver load` to store version in the format XX.XX.XX.XX: for example, 1020304 is version 1.2.3d. You can check this score to enforce a min/max version of DU is used.