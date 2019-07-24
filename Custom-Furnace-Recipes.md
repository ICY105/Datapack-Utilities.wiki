Give the item the nbt tag `du_smelt_id:X`, where X is a unique integer. Best to make it arbitrarily high to avoid conflicts.

Then, extend the function tag `#du:furnace_recipes/#du:smoker_recipes/#du:blast_furnace_recipes` with your recipe function(s) (You can add the same function to multiple tags if you want it to run for multiple furnace types). Copy this line of code for each recipe in the function:

`execute if score in_0 du_data matches <item smelt id> run replaceitem block ~ ~ ~ container.2 <output>{<nbt>}`

Note that this system only supports custom items with the special tag, and currently cannot be used to add recipes for other items (i.e. normal minecraft tools). This is to prevent lag, and will most likely not change.

### Using API on a Custom Furnace
If you have a custom furnace (for example, the Electric Furnace from Mechanziation), then give the marker entity the tag `du_furnace`. Not 100% guaranteed to work, but it should be able to use the custom recipes.