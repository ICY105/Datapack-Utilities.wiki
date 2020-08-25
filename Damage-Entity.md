Damages an entity by a specific amount. Works on players!

```
# How much damage to add, to 1 decimal place (200 is 10 hearts).
scoreboard players set $entity.in_0 du_data <damage>

# Set to 1 to ignore armor.
scoreboard players set $player.in_0 du_data <ignore armor>

function du:entity/damage_entity
```

### Relevant Code Locations
* [Add Damage Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/player/add_damage.mcfunction)
* [Process Damage Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/player/damage.mcfunction)