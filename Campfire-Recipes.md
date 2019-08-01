Give the item the nbt tag `du_smelt_id:X`, where X is a unique integer. Best to make it arbitrarily high to avoid conflicts. If your custom item cannot be inserted into the campfire, create a normal vanilla custom recipe to enable it to be added.

Then, extend the function tag `#du:campfire_recipes` with your recipe function(s). Then, copy this line of code for each recipe in the function:

`execute if score in_0 du_data matches <item smelt id> run summon item...`

Note that this system only supports custom items with the special tag, and currently cannot be used to add recipes for other items (i.e. normal minecraft tools). This is to prevent lag, and will most likely not change.
