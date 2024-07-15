# [Tinker's Construct Modifiers Format]
I'd recommend using the mod TiC Tooltips to see more information about modifiers.

***

* **General Format:** <br>
_`[Tinkers:[I:{integer modifiers}B:{byte modifiers}F:{float modifiers}IA:{integer array modifiers}]]`_ <br>
Each section is optional, but they must be in the order Integer, Byte, Float, Integer Array. Each section can contain multiple modifiers separated by commas. Below are the supported modifiers organized by section.
* **Integer Modifiers:** These can be any integer, almost always positive. They will match items with the given value or greater. <br>
> HarvestLevel <br>
> 	MiningSpeed <br>
> 	Beheading <br>
> 	Fiery (25 Blaze Powder per modifier slot) <br>
> 	Necrotic (Called Life Steal in the tooltip.) <br>
> 	Unbreaking (Called Reinforced in the tooltip.) <br>
> 	Moss (Called Auto-Repair in the tooltip. Ball of Moss sets it to 3.) <br>
* **Byte Modifiers:** These are 1 or 0, where 1 means true and 0 means false. They will match items with the exact value given. <br>
> 	Lava (Called Auto-Smelt in the tooltip.) <br>
> 	Emerald (Called Durability +50% in the tooltip.) <br>
> 	Diamond (Called Durability +500 in the tooltip.) <br>
> 	SilkTouch (Called Silky in the tooltip.) <br>
> 	Broken (Whether the tool is broken or not.) <br>
> 	Flux (If the tool uses RF instead of durability.) <br>
* **Float Modifiers:** These can be any decimal number. If positive, they will match items with the given value or greater. If negative, they will match items with the given value or smaller. If zero, they will match items with exactly zero. <br>
> 	Knockback (Goes up 0.1 at a time. 10 Pistons per modifier slot) <br>
> 	Shoddy (positive values indicate Stonebound, negative values indicate Jagged.) <br>
* **Integer Array Modifiers:** These can be any integer, always positive. They will match items with the given value or greater. <br>
> 	Redstone (Called Haste in the tooltip. 50 Redstone per modifier slot) <br>
> 	ModAttack (Called Sharpness in the tooltip. 72 Quartz per modifier slot) <br>
> 	ModSmite (Called Smite in the tooltip. 36 Consecrated Soil per modifier slot) <br>
> 	ModAntiSpider (Called Bane of Arthropods in the tooltip. 4 Fermented Spider Eyes per modifier slot) <br>
> 	Lapis (Called Luck in the tooltip. Fortune for pickaxes, Looting for swords. 450 Lapis Lazuli is the maximum) <br>
 <br>
Any arbitrary modifier added by other mods should work as long as you put it in the correct section. The above modifiers will look nicer in NEI though.

***

Some examples:
* **Matches any Tinker's Construct tool:** <br>
`[Tinkers:[]]`
* **Matches any tool that's had at least one Blaze Powder added to it:** <br>
`[Tinkers:[I:{Fiery:1}]]`
* **Matches any tool with Auto-Smelt:** <br>
`[Tinkers:[B:{Lava:1}]]`
* **Matches any tool that isn't broken:** <br>
`[Tinkers:[B:{Broken:0}]]`
* **Matches a tool that's Jagged, with at least one Redstone added to it, with a Diamond added to it, and with a Harvest Level of at least 1 (stone pickaxe level):** <br>
`[Tinkers:[I:{HarvestLevel:1}B:{Diamond:1}F:{Shoddy:-1.0}IA:{Redstone:1}]]`
* **Matches a tool that's Stonebound 2, with Auto-Smelt, with Beheading 1 or greater, with a Ball of Moss added to it, with at least one full modifier of Fiery (25 Blaze Powder), and with at least half a modifier of Knockback (5 Pistons):** <br>
`[Tinkers:[I:{Beheading:1,Moss:3,Fiery:25}B:{Lava:1}F:{Shoddy:2.0,Knockback:0.5}]]`
