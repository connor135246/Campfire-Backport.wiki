# [Campfire Extinguishers / Ignitors]
There are 3 sections to this one. Separate each section with a /.
* The first section is the way this extinguisher / ignitor can be used.
It can be "left" or "right", for left click or right click.
Since right clicking a campfire checks for cooking recipes first, you might want to set this to "left" if the input is also a cooking recipe input.
Additionally, you can add "+dispensable" to make this extinguisher/ignitor work in a dispenser as well. More on this in a second.
* The second section is [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D), but there are some differences.
If you added "+dispensable" to the first section, [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D) shouldn't be an NBT-only input.
If you do add "+dispensable" to an NBT-only input, it'll be treated as not having "+dispensable" and you'll get a warning in console.
USE CAUTION when assigning "+dispensable", if the item you specify already has a dispenser behaviour, that behaviour will be overwritten.
For example, if you add "+dispensable" to a fire charge, dispensers will no longer fire them as projectiles.
This is just because of the way dispenser behaviours work in minecraft.
IMPORTANT: Dispenser behaviours are ONLY registered when the game is loaded!
When you add a dispensable recipe from the in-game config screen, it won't actually be dispensable until you quit and reload!
In the same way, if you remove a dispensable recipe, it won't actually stop being dispensable until you quit and reload!
* The third section is what should happen after extinguishing / igniting the campfire.
"damageable" means the item used will be damaged by the "@number" from the [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D).
"stackable" means the item used will be reduced in stack size by the "@number" from the [[Custom Input]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Input%5D).
"none" means neither of these things will happen.
Additionally, you can specify an item to be added to the inventory afterward by putting a >, and then a [[Custom Output]](https://github.com/connor135246/Campfire-Backport/wiki/%5BCustom-Output%5D).

***

Some example extinguishers/ignitors:
* **Right-clicking with a snow block turns into 2 snowballs and can be used from a dispenser** <br>
_right+dispensable/minecraft:snow/stackable>minecraft:snowball@2_
* **Right-clicking with a milk bucket turns into an empty bucket** <br>
_right/minecraft:milk_bucket/stackable>minecraft:bucket_
* **Left-clicking with any sword enchanted with fire aspect and can be used from a dispenser** <br>
_left+dispensable/class:net.minecraft.item.ItemSword[ench:20,1]/damageable_
* **Right-clicking with any shovel and can be used from a dispenser** <br>
_right+dispensable/tool:shovel/damageable_
* **Left-clicking with any Tinker's Construct tool that has Auto-Smelt** <br>
_left/[Tinkers:[B:{Lava:1}]]/damageable_
* **Left-clicking with 5 of any stickWood and can be used from a dispenser** <br>
_left+dispensable/ore:stickWood@5/stackable_
* **Left-clicking with a bow enchanted with flame damages it by 10 points** <br>
_left/minecraft:bow[ench:50,1]@10/damageable_
* **Right-clicking with immersive engineering's jerrycan with at least 1000 mB of water (uses the water)** <br>
_right/ImmersiveEngineering:jerrycan[Fluid:"water",MinAmount:1000]/none_
* **Right-clicking with a wooden sword returns a wooden sword enchanted with fire aspect** <br>
_right/minecraft:wooden_sword/stackable>minecraft:wooden_sword[ench:20,2]_
* **Left-clicking with 3 of any stairs enchanted with fire aspect of at least level 3 returns a lit furnace named Oops** <br>
_left/class:net.minecraft.block.BlockStairs[ench:20,3]/stackable>minecraft:furnace:1{display:{Name:"Oops"}}_