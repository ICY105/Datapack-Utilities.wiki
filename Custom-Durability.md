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

# 1.14 Format

To enable custom durability, give the item this NBT tag: `du_dur:{dur:#,max_dur:#,item_dur:#}`
* `dur`: the current durability of the item. This should start the same as max_dur.
* `max_dur`: the maximum durability of the item.
* `item_dur`: The normal durability of the item- i.e. set this to 1512 if you are adding custom durability to a diamond tool. If the item does not have durability, set this to 0. Additionally, if you are using an Unbreakable item, set this to 0.