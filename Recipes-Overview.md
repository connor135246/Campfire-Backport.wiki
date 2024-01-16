# Recipes Overview
You can add custom cooking recipes and custom extinguishers/ignitors to the campfire. There are some already added in the config by default.

## CraftTweaker
You can add cooking recipes and extinguishers/ignitors with CraftTweaker:
* [Campfire Cooking Recipes (CraftTweaker)](https://github.com/connor135246/Campfire-Backport/wiki/CraftTweaker-%5BCampfire-Cooking-Recipes%5D)
* [Campfire Extinguishers / Ignitors (CraftTweaker)](https://github.com/connor135246/Campfire-Backport/wiki/CraftTweaker-%5BCampfire-Extinguishers-&-Ignitors%5D)  

## Config
You can add cooking recipes and extinguishers/ignitors in the config without CraftTweaker:
* [Campfire Cooking Recipes (Config)](https://github.com/connor135246/Campfire-Backport/wiki/%5BCampfire-Cooking-Recipes%5D)
* [Campfire Extinguishers / Ignitors (Config)](https://github.com/connor135246/Campfire-Backport/wiki/%5BCampfire-Extinguishers-&-Ignitors%5D)  

> Note: In the config, you add recipes and extinguishers/ignitors separately for regular and soul campfires. To reduce the need for copy-pasting, the **Inheritance** config options make one type of campfire inherit config recipes from the other.


There are also some config options related to recipes that can't be changed from CraftTweaker.
* **Auto Recipe Discovery**: automatically adds furnace recipes that make food to the campfire's recipes.
* **Auto Recipe Discovery Blacklist**: blacklist particular inputs from Auto Recipe Discovery.
* **Default Cooking Times**: the default cooking time for recipes that don't specify a cooking time.

By default, a few cooking recipes and extinguishers/ignitors are defined in the config. Also, **Auto Recipe Discovery** is turned on.  

## Removing Recipes
You can't remove recipes with CraftTweaker. To remove the default recipes, you have to delete them from the config.  
* Default cooking recipes are defined in **Custom Recipes (Regular)**. Cooking recipes are also added by **Auto Recipe Discovery** which defaults to "both".  
* Default extinguishers are defined in **Custom Extinguishers (Regular)**.  
* Default ignitors are defined in **Custom Ignitors (Regular)**.

***

Tips:
* Pressing the "uses" hotkey when hovering over a campfire in NEI will bring up all Recipes and Extinguishers / Ignitors.
* Cooking times in NEI are rounded to an easily readable number of seconds or minutes. Holding Shift will display times in exact ticks.
* Wildcard inputs will display in NEI as a written book.
* If a mod adds an item with unusual characters in its id, the in-game config GUI may prevent you from entering it. In that case, you'll have to edit the config file directly.