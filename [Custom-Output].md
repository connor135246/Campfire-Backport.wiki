# [Custom Output]

It's based on a namespaced Item.
* Namespaced Items are in the format "modid:name:metadata". <br>
The ":metadata" part is optional. If it isn't there, it defaults to 0. <br>
For example, _minecraft:coal_ and _minecraft:coal:0_ both refer to coal, and _minecraft:coal:1_ refers to charcoal. <br>
Once you've typed out your namespaced Item, you can add optional modifiers to the recipe.
* The first modifier is the NBT. Type it out exactly like you would in a command. <br>
For example, _minecraft:diamond_pickaxe{display:{Name:"Super Pick"}}_. <br>
Or you can use one of the special formats from [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D) (but NOT [[Tinker's Construct Modifiers Format]](https://github.com/connor135246/Campfire-Backport/wiki/%5BTinker's-Construct-Modifiers-Format%5D)). <br>
For example, _minecraft:stone_axe[ench:16,3]_.
* The second modifier is the number of outputs. You can set it by adding @number to the end of your output. <br>
For example, _minecraft:dye:4@2_ or _mineraft:iron_ingot@13_ or _minecraft:stone_axe[ench:16,3]@64_. <br>
It's set to 1 by default if not included.
