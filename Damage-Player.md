Damages a players by a specific amount. Can set to use or ignore armor.

```
# How much damage to add, to 1 decimal place (200 is 10 hearts).
scoreboard players set $player.in_0 du_data <damage>
# Set to 1 to ignore armor.
scoreboard players set $player.in_0 du_data <ignore armor>
function du:player/add_damage
```
