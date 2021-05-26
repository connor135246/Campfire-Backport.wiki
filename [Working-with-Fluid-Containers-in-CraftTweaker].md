# [Working with Fluid Containers in CraftTweaker]
Some items store fluids as NBT. Some items don't, such as buckets of fluids. And some mods add multiple kinds of buckets!  
If only there was some way to deal with all possibilities at the same time, instead of having to make a recipe for each one...  
  
That's right! Campfire Backport adds a method that does that!  
  
`.transformFluid(String fluidName, int minAmount, @Optional Boolean reuse)`  
- `String fluidName`  
The name of the fluid.  
- `int minAmount`  
The amount (in mB) of fluid.  
Can't be negative.  
- `@Optional Boolean reuse`  
If true, makes the ingredient reusable.  
If not included, defaults to true.  <br>
&emsp;Since fluid containers generally don't want the container itself to be consumed, only the fluid, this option is on by default.  
&emsp;You shouldn't need to worry about this option at all for campfire recipes or extinguishers/ignitors, but it's here just in case.  

**Tip:**  
This method is especially useful when combined with wildcard IIngredients.  
For example, `<*>.transformFluid("water", 1000)` will match anything containing at least 1000 mB of water.  
This includes Water Buckets or Water Bottles or any fluid tank item with at least 1000 mB of water.  
It also automatically removes the water - Water Buckets will turn into empty Buckets, Water Bottles will turn into empty Bottles, and fluid tanks will have 1000 mB of water removed.  


Some examples of this method:  
- **Right-clicking with anything with at least 1000 mB of water will extinguish campfires and use up the water**  
    `mods.campfirebackport.addCampfireExtinguisher("both", <*>.transformFluid("water", 1000), "none");`  
- **Right-clicking with any Thermal Expansion tank with at least 150 mB of lava will ignite campfires and use up the lava**  
    `mods.campfirebackport.addCampfireIgnitor("both", <ThermalExpansion:Tank:*>.transformFluid("lava", 150), "none");`  
- **After 600 ticks, 1000 mB of water and 1000 mB of lava are consumed from two items to make obsidian**  
    `mods.campfirebackport.addCampfireRecipe("both", [<*>.transformFluid("lava", 1000), <*>.transformFluid("water", 1000)], <minecraft:obsidian>, 600);`  
- **You can craft water blocks out of anything containing 1000 mB of water**  
    `recipes.addShapeless(<minecraft:water>, [<*>.transformFluid("water", 1000)]);`  