## 1.13 Format

To enable custom durability, an item needs 3 NBT tags- `Unbreakable:1b`, `du_durability:1b`, and a custom attribute modifier. Example:
* `give @p minecraft:golden_sword{du_durability:1b,Unbreakable:1b,AttributeModifiers:[{AttributeName:"du.durability",Name:"du.durability",Amount:10,Operation:0,UUIDLeast:12345,UUIDMost:12345,Slot:"mainhand"}]}`

The attribute holds the following information:
* The first attribute in the list is the one used for durability, so more attributes can (and usually will need to be) specified.
* `AttributeName`/`Name`: affects attribute type, and can be custom. Custom names can be localized in a resourcepack to have display anything. If a vanilla type is used, than the attribute's value will be changed as the durability changes.
* Amount: Durability remaining. This can be anything > 0.
* Slot: displays a slot type. Recommended to be the slot associated with the tools type.

### Manually Damage Tool

```
/function du:player/damage_held_item
in_0 du_data: Amount to damage item.
```

## 1.14 Format

To enable custom durability, give the item this NBT tag: `du_dur:{enabled:1b,max_dur:#}`
* `enabled`: If item should use custom durability.
* `max_dur`: the maximum durability of the item.

Notes:
* The new format uses the durability bar to display durability. Lore is also used.
* Changes in custom durability reflect changes in real durability- meaning mending and unbreaking both work.
* To manually damage/repair, just modify the real damage of the item.
* For unbreakable items, or items that do not have durability, any time the tool is used 1 durability is used. This currently only works for attacking entities with the item. Mending does not work on these items.