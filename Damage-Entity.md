Damages an entity by a specific amount. Works on players!

```
# How much damage to add, to 1 decimal place (200 is 10 hearts).
scoreboard players set $entity.in_0 du_data <damage>

# Set to 1 to ignore armor.
scoreboard players set $entity.in_1 du_data <ignore armor>

function du:entity/damage_entity
```

### Relevant Code Locations
* [Entity Damage Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/entity/damage_entity.mcfunction)