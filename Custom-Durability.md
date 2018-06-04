To enable custom durability, an item needs 3 NBT tags- `Unbreakable:1b`, `du_durability:1b`, and a custom attribute modifier. Example:
* `give @p minecraft:golden_sword{du_durability:1b,Unbreakable:1b,AttributeModifiers:[{AttributeName:"generic.damage",Name:"generic.damage",Amount:10,Operation:0,UUIDLeast:12345,UUIDMost:12345,Slot:"mainhand"}]}`

The attribute holds the following information:
* The first attribute in the list is the one used for durability, so more attributes can (and usually will need to be) specified.
* `AttributeName`/`Name`: what it is called. Custom names can be localized in a resourcepack to have custom names. Also controls which attribute it modifies if set to one of the vanilla attributes.
* Amount: Durability remaining. This can be anything > 0.
* Slot: displays a slot type. Recommended to be the slot associated with the tools time.
