## Custom Durability

To enable custom durability, give the item this NBT tag: `du_dur:{enabled:1b,max_dur:#}`
* `enabled`: If item should use custom durability.
* `max_dur`: the maximum durability of the item.

Notes:
* The new format uses the durability bar to display durability. Lore is also used.
* Changes in custom durability reflect changes in real durability- meaning mending and unbreaking both work.
* To manually damage/repair, just modify the real damage of the item.
* For unbreakable items, or items that do not have durability, any time the tool is used 1 durability is used. This currently only works for attacking entities with the item. Mending does not work on these items.

### Relevant Code Locations
* [Custom Durability Folder](https://github.com/ImCoolYeah105/Datapack-Utilities/tree/master/data/du/functions/player/durability)