Give the item the nbt tag `du_smelt_id:X`, where X is a unique integer. Best to make it arbitrarily high to avoid conflicts.

Then, extend the function tag `#du:furnace_recipes` with a recipe function. Use this line of code for each recipe:

`execute if score in_0 du_data matches <item smelt id> run replaceitem block ~ ~ ~ container.2 <output>{<nbt>}`