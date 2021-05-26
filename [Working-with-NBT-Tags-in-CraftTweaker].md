# [Working with NBT Tags in CraftTweaker]
By default, CraftTweaker has two methods related to NBT tags. `.withTag(tag)` puts a tag on an item. `.onlyWithTag(tag)` puts a condition for an ingredient to have a tag.
- To make an input require specific NBT tags, use `.withTag(tag)` AND `.onlyWithTag(tag)`.  
`.withTag(tag)` makes the item appear with those tags in NEI.  
`.onlyWithTag(tag)` actually sets the condition.
- To make an output have specific NBT tags, use `.withTag(tag)`.

These two commands are good enough for most people.  
But have you ever wanted your input to allow a range of NBT values? Or perhaps you want a recipe to use up the NBT of an item?  
Campfire Backport adds a method that lets you do this. This method isn't just for Campfire Backport either - it will also work for vanilla recipes!

`.onlyWithTagAdvanced(String tag, @Optional Boolean reuse)`  
- `String tag`  
A string that can be parsed into NBT. It can also have some special modifiers. <br> <br>
&emsp;Here are the 4 modifiers, with examples:  
   - Minimum - `(min)`  
	`<minecraft:diamond_sword:*>.onlyWithTagAdvanced("{ench: [{id: 20, lvl: 1 (min)}]}")`  
	The `(min)` next to the `lvl` tag means the `lvl` can be greater than or equal to the value.  
	Enchantment ID 20 is Fire Aspect. This example matches any Diamond Sword that has Fire Aspect of level 1 or higher.
   - Cost - `(cost)`  
	`<ThermalExpansion:igniter>.onlyWithTagAdvanced("{Energy: 400 (cost)}")`  
	The `(cost)` next to the `Energy` tag means the `Energy` can be greater than or equal to the value. It also uses up the value afterward.  
	This example matches any Flux Igniter that has at least 400 RF. Afterward, it removes 400 RF from the Flux Igniter.
   - Maximum - `(max)`  
	`<minecraft:diamond_pickaxe:*>.onlyWithTagAdvanced("{RepairCost: 4 (max)}")`  
	The `(max)` next to the `RepairCost` tag means the `RepairCost` can be less than or equal to the value.  
	This example matches any Diamond Pickaxe that has been combined in an anvil, but not too many times.
   - Anything - `(any)`  
	`<ExampleMod:ExampleItem>.onlyWithTagAdvanced("{Coordinates: [300, 64 (any), -300]}")`  
	The `(any)` next to the second value in the array means it can be any value.  
	ExampleItem has NBT that saves x,y,z coordinates in an array. This will match any ExampleItem that has saved the x value as 300 and the z value as -300, no matter what the saved y value is. 

&emsp;&emsp;&emsp;You can have as much NBT with as many different modifiers as you want.  
&emsp;&emsp;&emsp;Any NBT without a modifier must match exactly, just like how `.onlyWithTag(tag)` works.


- `@Optional Boolean reuse`  
If true, and the tag has a Cost modifier, makes the ingredient reusable.  
If the tag doesn't have any Cost modifiers, this value doesn't matter.  
If not included, defaults to true. <br> <br> 
&emsp;Since Cost modifiers generally don't want the input item itself to be consumed, only the NBT, this option is on by default.  
&emsp;You shouldn't need to worry about this option at all for campfire recipes or extinguishers/ignitors, but it's here just in case.  


Some examples of this method:  
- **Diamond Swords enchanted with Fire Aspect of at least level 1 will light campfires and will lose 1 durability**  
	`mods.campfirebackport.addCampfireIgnitor("both", <minecraft:diamond_sword:*>.onlyWithTagAdvanced("{ench: [{id: 20, lvl: 1 (min)}]}"), "damageable", 1);`
- **Thermal Expansion Flux Igniters will light campfires at the cost of 400 RF**  
	`mods.campfirebackport.addCampfireIgnitor("both", <ThermalExpansion:igniter>.onlyWithTagAdvanced("{Energy: 400 (cost)}"), "none");`
- **Enchanted Books named "Wowie!" that have Luck of the Sea of at least level 1 will extinguish campfires**  
    `mods.campfirebackport.addCampfireExtinguisher("both", <minecraft:enchanted_book>.onlyWithTagAdvanced("{StoredEnchantments: [{id: 61, lvl: 1 (min)}], display: {Name: \"Wowie!\"}}"), "none");`
- **After 100 ticks, A Diamond Hoe named "Cook me" that is enchanted with Unbreaking of at least level 2 turns all of its remaining durability into Wheat**  
	`mods.campfirebackport.addCampfireRecipe("both", <minecraft:diamond_hoe:*>.onlyWithTagAdvanced("{ench: [{id: 34, lvl: 2 (min)}], display: {Name: \"Cook me\"}}").transformDamage(), <minecraft:wheat>, 100);`
- **After 1000 ticks, any Thermal Expansion Capacitor on a campfire will turn all of its stored RF into diamonds one at a time**  
	`mods.campfirebackport.addCampfireRecipe("both", <ThermalExpansion:capacitor:*>.onlyWithTagAdvanced("{Energy: 1 (cost)}"), <minecraft:diamond>, 1000);`
- **Thermal Expansion Flux Igniters can be crafted into Fire blocks for 400 RF each**  
	`recipes.addShapeless(<minecraft:fire>, [<ThermalExpansion:igniter>.onlyWithTagAdvanced("{Energy: 400 (cost)}")]);`
- **A Diamond Sword enchanted with Fire Aspect of at least level 1 crafted with a Pig Spawn Egg will make 3 Cooked Porkchops, and the Diamond Sword will lose 1 durability**  
	`recipes.addShapeless(<minecraft:cooked_porkchop> * 3, [<minecraft:spawn_egg:90>, <minecraft:diamond_sword:*>.onlyWithTagAdvanced("{ench: [{id: 20, lvl: 1 (min)}]}").transformDamage()]);`

***

Tips:  
- Some items store fluids as NBT. For example, Thermal Expansion Tanks. But don't use `.onlyWithTagAdvanced` for those! Instead, take a look at [[Working with Fluid Containers in CraftTweaker]](https://github.com/connor135246/Campfire-Backport/wiki/%5BWorking-with-Fluid-Containers-in-CraftTweaker%5D).
