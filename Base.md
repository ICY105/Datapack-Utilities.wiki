## General Features

Base has the following timer scores:

    timer_2 du_data
    timer_10 du_data
    timer_20 du_data
    timer_100 du_data

These are 2, 10, 20, and 100 tick timers respectively. You can check there scores with `execute if score timer_x du_data matches y`.

## 1.14 Features

DU has a static loaded region with a shulker box, sign, and jukebox at the following location:
* Jukebox: -29999999 0 1600. Used for storing permanent data on the Jukebox's item. To use, insert a namespace NBT tag onto the item's tag- ie. `data modify block -29999999 0 1600 RecordItem.tag.<namespace> set value {}`. You can then add any data you want inside that NBT tag. Avoid editing DU's or other datapacks data.
* Shulkerbox: -29999999 0 1601. Used for temporarily copying items into the box for NBT manipulation.
* Sign: -29999999 0 1602. Used for resolving chat JSON tags so they can be copied into other areas.