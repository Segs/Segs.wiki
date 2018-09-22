_Work in progress, feel free to suggest changes, ways that things would work better, real code instead of pseudocode, massive problems that I overlooked..._

Some suggested reading for how powers worked:
* [Wiki page on Limits](https://paragonwiki.com/wiki/Limits) - Useful for attribite numbers
* [Player made Classes.xls](http://web.archive.org/web/20090321043524/http://home.comcast.net/~ksonnad/classes.xls) - attributes as they change per level, not sure if there's any data we don't have, but it's interesting.
* [Archive version of RedToMax's city of data](http://web.archive.org/web/20140821064801/http://tomax.cohtitan.com/data/powers/powerset.php?id=Blaster_Ranged.Assault_Rifle) - Some links don't work, can't scale by level, but a lot of values for powers at level 50
* **[Player Guide to Power Data](http://web.archive.org/web/20120904212849/http://boards.cityofheroes.com/showthread.php?p=264636) Numbers and formulas**

***

1. If I'm reading that last guide correctly, the effects of power are `base_value x level_modifier x archetype_modifier`
1. archetype_modifier being a chart of each attribute by each archetype.
1. level_modifier being a combination of the combat level x a modifier that changes unevenly, so it needs a chart.
* Both of those can be hardcoded into data, or read from a file so servers can customize archetypes, etc.
***

 The base_values would have to be stored for every power, and every effect that the power changes.
 *  So a Json/Lua file containing every power in the same structure as powers.bin, so it can be accessed in parallel to other stats, like range.
 * effects stored something like `"brawl": [damage: [value: 5.0, damagetype: smashing]]` or `healing[value: 20]`
 * buffs could be stored in these effects as well `buff: [attribute: meleedefense, value: 3.5, duration: 30]`