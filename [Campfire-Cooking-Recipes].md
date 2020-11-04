# [Campfire Cooking Recipes]
There are up to 6 sections in this one. Separate each section with a /.
* The first section is anywhere from one to four [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D), each separated with an &.
* The second section is the output [[Custom Output]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Output%5D).
* The third section is the cooking time, which is optional. <br> 
It's the number of ticks until the item cooks. <br>
For inputs that are more than one item, all items must have reached this cooking time.  <br>
If cooking time is not given, it defaults to 600. 
* The fourth section is the signal fire setting, which is optional. <br>
It can be "signal" or "notsignal" or "any". <br>
"signal" means the campfire must be a signal fire to cook the item. <br>
"notsignal" means the campfire must NOT be a signal fire to cook the item. <br>
"any" means it doesn't matter, which is the default.
* The fifth section is the byproduct [[Custom Output]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Output%5D), which is optional. <br> 
It's simply another output that can have a chance to be produced.
* The sixth section is the byproduct chance, which is optional. <br> 
It's a decimal number between 0.0 and 1.0 representing the chance for the byproduct. <br>
If byproduct chance is not given, it defaults to 1.0 (100%).

Some example recipes:

* **A raw porkchop turns into a cooked porkchop:** <br>
_minecraft:porkchop/minecraft:cooked_porkchop_
* **An unlit campfire turns into a lit campfire:** <br>
_campfirebackport:campfire_base/campfirebackport:campfire_
* **Regular stone bricks turns into cracked stone bricks:** <br>
_minecraft:stonebrick:0/minecraft:stonebrick:2_
* **Sand or red sand turns into glass:** <br>
_minecraft:sand/minecraft:glass_
* **A birch log turns into 2 charcoal after 1 minute:** <br>
_minecraft:log:2/minecraft:coal:1@2/1200_
* **4 rotten flesh turns into 2 leather after 600 ticks:** <br>
_minecraft:rotten_flesh@4/minecraft:leather@2_
* **Any music disc turns into a diamond after 4321 ticks, but only on signal fire campfires:** <br>
_ore:record/minecraft:diamond/4321/signal_
* **4 items in the logWood ore dictionary turns into 5 charcoal after 30 seconds, but only on campfires that aren't signal fires:** <br>
_ore:logWood@4/minecraft:coal:1@5/600/notsignal_
* **1 brown mushroom, 1 red mushroom, and 1 bowl turns into mushroom stew after 63 ticks, but only on signal fire campfires:** <br>
_minecraft:brown_mushroom&minecraft:red_mushroom&minecraft:bowl/minecraft:mushroom_stew/63/signal_
* **1 bucket of milk, 1 wheat, 1 sugar, and 1 egg turns into a cake, and returns a bucket:** <br>
_minecraft:milk_bucket&minecraft:wheat&minecraft:sugar&minecraft:egg/minecraft:cake/600/any/minecraft:bucket_
* **1 carrot and 3 gold nuggets turns into a golden carrot:** <br>
_minecraft:carrot&minecraft:gold_nugget@3/minecraft:golden_carrot_
* **An undamaged wooden sword is enchanted with fire aspect II after 5 seconds:** <br>
_minecraft:wooden_sword:0/minecraft:wooden_sword[ench:20,2]/100_
* **2 iron pickaxes each enchanted with efficieny of at least level 2 turns into a damaged diamond pickaxe after 5 minutes:** <br>
_minecraft:iron_pickaxe[ench:32,2]@2/minecraft:diamond_pickaxe:900/6000_
* **3 items in the blockGlass ore dictionary enchanted with smite level 4 or higher turns into 4 gold ingots named "Stewart" and enchanted with knockback 10 and looting 6:** <br>
_ore:blockGlass[ench:17,4]@3/minecraft:gold_ingot{display:{Name:"Stewart"},ench:[{id:19,lvl:10},{id:21,lvl:6}]}@4_
* **Any item enchated with sharpness of at least level 1 turns into an egg:** <br>
_[ench:16,1]/minecraft:egg_
* **3 of any pickaxe turns into a diamond hoe with knockback 10 after 1 second:** <br>
_tool:pickaxe@3/minecraft:diamond_hoe[ench:19,10]/20_

***

Tips:
* Pressing the "uses" hotkey when hovering over a campfire in NEI will bring up all Recipes and Extinguishers / Ignitors.
* Check the console for error messages if your input didn't parse! 
* The NBT modifier doesn't check for valid NBT formatting! All it checks is that there's something between two {} curly brackets. Error messages will be printed to console if your NBT failed to parse.
* Recipes and Extinguishers/Ignitors are sorted based on their input.  <br>
Recipes created by Auto Recipe Discovery are lowest, followed by Data inputs, followed by Class inputs, followed by Ore Dictionary inputs, followed by Item inputs that don't specify a meta, followed by Item inputs that do.
Within each of these categories, inputs with NBT data have higher priority, and inputs that use more than one item have the most priority.
When you try to use an item on a campfire, it will use whatever recipe matches first. (Also, Recipes are checked before Extinguishers/Ignitors.) 
This allows you to have, for example, an Ore Dictionary recipe that applies to every logWood, but allows you to override it for specific logWood if you'd like. <br>
Check the order of your recipes by setting the config option #Debug: Print Campfire Recipes to true, or just viewing recipes in NEI.