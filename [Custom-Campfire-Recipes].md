# [Custom Campfire Recipes]
There are 3 sections to this one. Separate each section with a /.
* The first section is [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D). "@number" is clamped between 1 and 4.
* The second section is [[Custom Output]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Output%5D).
* The third section is the cooking time, which is optional. For inputs that are more than one item, all items must have reached this cooking time. If cooking time is not given, it defaults to 600. 
* The fourth section is the signal fire setting, which is optional. It can be "signal" or "notsignal". "signal" means the campfire must be a signal fire to cook the item. "notsignal" means the campfire must not be a signal fire to cook the item. If not included, whether or not the campfire is a signal fire doesn't matter.

***

Some example recipes:

* **A raw porkchop turns into a cooked porkchop:** <br>
_minecraft:porkchop/minecraft:cooked_porkchop_
* **An unlit campfire turns into a lit campfire:** <br>
_campfirebackport:campfire_base/campfirebackport:campfire_
* **Regular stone bricks turns into cracked stone bricks:** <br>
_minecraft:stonebrick:0/minecraft:stonebrick:2_
* **Sand or red sand turns into glass:** <br>
_minecraft:sand/minecraft:glass_
* **4 rotten flesh turns into 2 leather after 600 ticks:** <br>
_minecraft:rotten_flesh@4/minecraft:leather@2_
* **A stick turns into 4 torches after 20 ticks:** <br>
_minecraft:stick/minecraft:torch@4/20_
* **A birch log turns into 2 charcoal after 1 minute:** <br>
_minecraft:log:2/minecraft:coal:1@2/1200_
* **4 items in the logWood ore dictionary turns into 5 charcoal after 30 seconds, but only campfires that aren't signal fires:** <br>
_ore:logWood@4/minecraft:coal:1@5/600/notsignal_
* **Any music disc turns into a diamond after 4321 ticks, but only on signal fire campfires:** <br>
_ore:record/minecraft:diamond/4321/onlysignal_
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