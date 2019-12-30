### Actions

The player will receive these tags respectively:

```
du_moving: whenever the player is currently moving.
du_jumping: if the player jumped this tick
```

### Unique Player Ids:

Every player has a unique scoreboard id on the objective `du_uuid`. This is derived from the player's UUID and is guaranteed to not change.

### Relevant Code Locations
* [Player Main](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/player/player.mcfunction)
* [UUID Function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/player/uuid/get_uuid.mcfunction)
* [Is Moving function](https://github.com/ImCoolYeah105/Datapack-Utilities/blob/master/data/du/functions/player/get_moving.mcfunction)
