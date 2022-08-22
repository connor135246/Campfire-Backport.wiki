# Command
The command "/campfirebackport" has six subcommands:<br>
* `/campfirebackport dumpinfo` <br>
Dumps a text file containing the information on this wiki to the config folder.
* `/campfirebackport nbt [player]` OR `/campfirebackport nbt <x> <y> <z>` <br>
Prints out the NBT of the player's held item OR the NBT of the tile entity at the location.
* `/campfirebackport locationinfo [player]` OR `/campfirebackport locationinfo <x> <z>`<br>
Prints out the IDs of the biome and the dimension at the location.
* `/campfirebackport getcampfire [player]` OR `/campfirebackport getcampfire <x> <y> <z>` <br>
Creates an item copy of the campfire block at the location, including NBT.
* `/campfirebackport reload` <br>
Reloads the config from file. Sends the new config to all players on the server. Useful if you want to change a config setting on a server without having to restart it.
* `/campfirebackport help` <br>
Displays this list of commands.