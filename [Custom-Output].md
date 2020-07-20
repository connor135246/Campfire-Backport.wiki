# [Custom Output]

It's based on a namespaced Item.
* Namespaced Items are in the format "modid:name:metadata". The ":metadata" part is optional. If it isn't there, it defaults to 0. For example, minecraft:coal and minecraft:coal:0 both refer to Coal, and minecraft:coal:1 refers to Charcoal. Once you've typed out your namespaced Item, you can add optional modifiers to the recipe.
* The first modifier is the NBT. Type it out exactly like you would in a command. For example, minecraft:diamond_pickaxe{display:{Name:"Super Pick"}}. Or you can use one of the special formats from [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D) (but NOT [[Tinker's Construct Modifiers Format]](https://github.com/connor135246/Campfire-Backport/wiki/%5BTinker's-Construct-Modifiers-Format%5D)). For example, minecraft:stone_axe[ench:16,3].
* The second modifier is the number of outputs. You can set it by adding "@number" to the end of your output. For example, minecraft:dye:4@2 or mineraft:iron_ingot@13 or minecraft:stone_axe[ench:16,3]@64. It's set to 1 by default if not included.

***

* **NOTE:** The NBT modifier doesn't check for valid NBT formatting! All it checks is that there's something between two {} curly brackets. Error messages will be printed to console if your NBT failed to parse.
