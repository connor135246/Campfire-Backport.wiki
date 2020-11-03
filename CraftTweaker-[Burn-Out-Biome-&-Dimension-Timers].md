# [Burn Out Biome / Dimension Timers]
Burn Out Biome / Dimension Timers are added with the command: <br>
`addBurnOutTimer(String types, Integer biomeId, Integer dimensionId, int timer);`
* `String types` <br>
The campfire types this timer applies to. Must be "regular", "soul", or "both".
* `Integer biomeId` <br>
The ID of the biome this rule should apply to.
If the biome shouldn't matter for this rule, put `null`.
* `Integer dimensionId` <br>
The ID of the dimension this rule should apply to.
If the dimension shouldn't matter for this rule, put `null`.
* `int timer` <br>
The number of ticks until the campfire will burn out.
Like in the Burn Out Timers config, setting it to -1 prevents the campfire from burning out.

Some example timers:
* **Soul campfires never burn out in the nether** <br>
`mods.campfirebackport.addBurnOutRule("soul", null, -1, -1);`
* **Regular campfires burn out after around a minute in swamp biomes** <br>
`mods.campfirebackport.addBurnOutRule("regular", 6, null, 1200);`
* **All campfires burn out immediately in ocean biomes that are in the nether** <br>
`mods.campfirebackport.addBurnOutRule("both", 0, -1, 0);`
* **Regular campfires burn out after around an hour in mushroom island biomes that are in the end** <br>
`mods.campfirebackport.addBurnOutRule("regular", 14, 1, 72000);`

***

Tips:
* Make sure you put your timers in order of highest priority to lowest priority. Campfires will use the first applicable rule to set their burn out timer. 
* If no timers apply, campfires will use the value from Burn Out Timers. 
* You'll be able to see the currently applicable burn out timer in NEI under Extinguishers / Ignitors.
* If you don't know your biome IDs, there are mods such as Tell Me that will output a list for you. Dimension IDs can be found in your saves. Some mods allow you to change biome or dimension IDs in their config.
* Pressing the "uses" hotkey when hovering over a campfire in NEI will bring up all Recipes and Extinguishers / Ignitors.
* When using a damageable item as an input, don't forget to set its damage as a wildcard. For example, `<minecraft:iron_sword>` only applies to undamaged iron swords, but `<minecraft:iron_sword:*>` applies to iron swords with any amount of damage.
* To make an input require specific NBT Tags, use `.withTag(tag)` AND `.onlyWithTag(tag)`. If you only put `.withTag(tag)`, it will be completely ignored. If you only put `.onlyWithTag(tag)`, it won't show up as having the tag in NEI.
* To make an output have specific NBT Tags, use `.withTag(tag)`.