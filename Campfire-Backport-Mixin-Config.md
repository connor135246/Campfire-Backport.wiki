# Campfire Backport Mixin Config

The config file `campfirebackportmixins.cfg` lets you toggle which mixins will be used. <br>
There's no in-game GUI for this config, and Minecraft must be restarted if you want to change the settings. <br>
If you're using the no-mixins version of Campfire Backport (the version number ends with -NM), this file won't exist. <br> <br>
Here's an overview of the mixins:
* Vanilla Mixins <br>
    `EntityPotion`: thrown splash potions will extinguish campfires near where they land <br>
    `EntitySmallFireball`: small fireballs (like those shot by blazes, or from dispensers with fire charges) will ignite campfires they hit <br>
    `PathFinder`: entities will try to avoid lit campfires when pathfinding, and will be able to path properly over unlit campfires <br>
* Mod Mixins <br>
_In order for mod compatibility mixins to be applied, the mod's .jar file has to be discovered before Minecraft launches._ <br>
_Avoid renaming mod .jar files! If the filename doesn't include the mod name (ignoring case) in it somewhere, the .jar will not be found by Campfire Backport and mixins can't be applied._
  * Witchery Mixins <br>
    `TileEntityCauldron`: campfires will be able to heat up witch's cauldrons just like fire <br>
    `TileEntityKettle`: campfires will be able to heat up kettles just like fire <br>
    `symbols.Incendio`: the Incendio symbol can ignite campfires <br>
    `symbols.Aguamenti`: the Aguamenti symbol can extinguish campfires <br>
    `brews.EntitySplatter`: the projectiles created by the Flame brew can ignite campfires <br>
    `brews.Extinguish`: the Extinguish brew can extinguish campfires <br>
  * Thaumcraft Mixins <br>
    `TileCrucible`: campfires will be able to heat up crucibles just like fire and lava <br>
    `TileThaumatorium`: campfires will be able to heat up thaumatoriums just like fire and lava