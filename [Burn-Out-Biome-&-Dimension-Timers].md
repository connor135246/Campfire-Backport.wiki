# [Burn Out Biome / Dimension Timers]
There are 3 sections to this one. Separate each section with a `/`.
* The first section is the campfire types this timer applies to. <br>
Must be `regular`, `soul`, or `both`.
* The second section is the biome and/or dimension id. <br>
Type `biome:id` or `dimension:id`. For biomes, the id can't be negative. <br>
You can give both a biome and dimension id at the same time, by putting an `&` between. <br>
For example, `biome:4&dimension:-1`.
* The third section is the number of ticks until the campfire will burn out. <br>
Like in the Burn Out Timers config, setting it to -1 prevents the campfire from burning out.

Some example timers:
* **Soul campfires never burn out in the nether** <br>
`soul/dimension:-1/-1`
* **Regular campfires burn out after around a minute in swamp biomes** <br>
`regular/biome:6/1200`
* **All campfires burn out immediately in ocean biomes that are in the nether** <br>
`both/biome:0&dimension:-1/0`
* **Regular campfires burn out after around an hour in mushroom island biomes that are in the end** <br>
`regular/dimension:1&biome:14/72000`

***

Tips:
* You'll be able to see the currently applicable burn out timer in NEI under Extinguishers / Ignitors.
* Make sure you put your timers in order of highest priority to lowest priority. Campfires will use the first applicable rule to set their burn out timer. 
* If no timers apply, campfires will use the value from Burn Out Timers. 
* If you don't know your biome IDs, there are mods such as Tell Me that will output a list for you. Dimension IDs can be found in your saves. Some mods allow you to change biome or dimension IDs in their config.