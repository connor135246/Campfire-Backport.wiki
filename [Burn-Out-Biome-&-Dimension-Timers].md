# [Burn Out Biome / Dimension Timers]
There are 3 sections to this one. Separate each section with a `/`.
* The first section is the campfire types this timer applies to. <br>
Must be `regular`, `soul`, or `both`.
* The second section is the biome and/or dimension ID. <br>
Type `biome:id` or `dimension:id`. <br>
You can give both a biome and dimension ID at the same time, by putting an `&` between. <br>
For example, `biome:4&dimension:-1`.
* The third section is the number of ticks until the campfire will burn out. 20 ticks is 1 second. <br>
Like in the Burn Out Timers config option, setting it to -1 prevents the campfire from burning out.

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
* WAILA will show a tooltip if the campfire you're looking at is currently burning out. The message changes depending on how long is left.
* You can reignite campfires that are currently burning out using any Campfire Ignitor. This resets their burn out timer.
* Make sure you put your timers in order of highest priority to lowest priority. Campfires will use the first applicable timer to set their burn out timer. 
* If no timers apply, campfires will use the value from the Burn Out Timers config option. 
* If you change a burn out timer, campfires that are already in the world won't realize immediately. Break and place them again for them to update.
* If you don't know your biome/dimension IDs, the command "/campfirebackport locationinfo" will tell you the IDs of your current dimension and biome. <br>
Also, there are mods such as Tell Me that will output a complete list of biome IDs for you. Dimension IDs can be found in your saves. Note that some mods allow you to change biome or dimension IDs in their config.