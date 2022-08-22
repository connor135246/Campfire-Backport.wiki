# [Burn Out Biome / Dimension Timers]
Burn Out Biome / Dimension Timers are added with the command: <br>
`addBurnOutTimer(String types, Integer biomeId, Integer dimensionId, int timer);`
* `String types` <br>
The campfire types this timer applies to. Must be `"regular"`, `"soul"`, or `"both"`.
* `Integer biomeId` <br>
The ID of the biome this timer should apply to. <br>
If the biome shouldn't matter for this timer, put `null`.
* `Integer dimensionId` <br>
The ID of the dimension this timer should apply to. <br>
If the dimension shouldn't matter for this timer, put `null`.
* `int timer` <br>
The number of ticks until the campfire will burn out. 20 ticks is 1 second. <br>
Like in the Burn Out Timers config option, setting it to -1 prevents the campfire from burning out.

Some example timers:
* **Soul campfires never burn out in the nether** <br>
`mods.campfirebackport.addBurnOutTimer("soul", null, -1, -1);`
* **Regular campfires burn out after around a minute in swamp biomes** <br>
`mods.campfirebackport.addBurnOutTimer("regular", 6, null, 1200);`
* **All campfires burn out immediately in ocean biomes that are in the nether** <br>
`mods.campfirebackport.addBurnOutTimer("both", 0, -1, 0);`
* **Regular campfires burn out after around an hour in mushroom island biomes that are in the end** <br>
`mods.campfirebackport.addBurnOutTimer("regular", 14, 1, 72000);`

***

Tips:
* You'll be able to see the currently applicable burn out timer in NEI under Extinguishers / Ignitors.
* WAILA will show a tooltip if the campfire you're looking at is currently burning out. The message changes depending on how long is left.
* You can reignite campfires that are currently burning out using any Campfire Ignitor. This resets their burn out timer.
* Make sure you put your timers in order of highest priority to lowest priority. Campfires will use the first applicable timer to set their burn out timer. 
* If no timers apply, campfires will use the value from the Burn Out Timers config option. 
* If you change a burn out timer, campfires that are already in the world won't realize immediately. Break and place them again for them to update.
* If you don't know your biome/dimension IDs, the command "/campfirebackport locationinfo" will tell you the IDs of your current dimension and biome. <br>
Also, there are mods such as Tell Me that will output a complete list of biome IDs for you. Dimension IDs can be found in your saves. Note that some mods allow you to change biome or dimension IDs in their config.