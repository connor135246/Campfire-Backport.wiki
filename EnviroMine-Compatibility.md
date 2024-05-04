# EnviroMine Compatibility
If you're using EnviroMine and want to have campfires warm you up, you can set it up using EnviroMine's config.

## Quick Method
1. Download [`campfirebackport.cfg`](https://raw.githubusercontent.com/connor135246/Campfire-Backport/master/enviromine/campfirebackport.cfg) which has some basic settings for campfires.
2. Go to your `config` folder in your `.minecraft`.
3. Go to `enviromine`, then `profiles`, then `default`, then `CustomProperties`.
4. Put `campfirebackport.cfg` there.
5. Launch Minecraft with EnviroMine and Campfire Backport. Campfires will now warm you up.

## Manual Method
1. Launch Minecraft with EnviroMine and Campfire Backport.
2. Go to EnviroMine's config.
3. Go to `Profile Settings` -> `default_Settings.cfg` -> `Config` and set `Generate Blank Configs` to `true`.  
When you click done, EnviroMine will generate configs for all of your mods and set the option back to `false`. This can take a while if you have a lot of mods! But once it's done, you'll be able to configure everything you want for every mod you have.  
Now that EnviroMine has generated default settings for campfires, you can enable temperature. 
4. Go to `Custom Configs` -> `campfirebackport.cfg` -> `blocks`. 
5. For lit campfires, open `tile_campfire_campfire`. For lit soul campfires, open `tile_soul_campfire_soul_campfire`. For lit foxfire campfires, open `tile_foxfire_campfire_foxfire_campfire`. For lit shadow campfires, open `tile_shadow_campfire_shadow_campfire`.  
I'd recommend setting the campfires to the same values as torches. That would be `Enable Temperature` to `true`, `Temperature` to `75.0`, and `Air Quality` to `-0.25`. You could also set `Sanity` to `0.1` for regular campfires (since they're meant to be cozy) and `-0.1` for soul campfires (since that's the value for Soul Sand).

# See also
[AstroTibs' EnviroMine for Galaxy Odyssey](https://www.curseforge.com/minecraft/mc-mods/enviromine-for-galaxy-odyssey) has some bug fixes and improvements to EnviroMine. It also has some compatibility with Campfire Backport: by default, campfires can heat cauldrons to purify dirty water. Thanks, AstroTibs!