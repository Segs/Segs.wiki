_Work in progress, feel free to suggest changes, ways that things would work better, real code instead of pseudocode, massive problems that I overlooked..._

Some suggested reading for how powers worked:
* [Wiki page on Limits](https://paragonwiki.com/wiki/Limits) - Useful for attribute numbers
* [Player made Classes.xls](http://web.archive.org/web/20090321043524/http://home.comcast.net/~ksonnad/classes.xls) - attributes as they change per level, not sure if there's any data we don't have, but it's interesting.
* [Archive version of RedToMax's city of data](http://web.archive.org/web/20140821064801/http://tomax.cohtitan.com/data/powers/powerset.php?id=Blaster_Ranged.Assault_Rifle) - Some links don't work, can't scale by level, but a lot of values for powers at level 50
* **[Player Guide to Power Data](http://web.archive.org/web/20120904212849/http://boards.cityofheroes.com/showthread.php?p=264636) Numbers and formulas**

***
## Things still needed to get powers 100% working:

### Values scaling by level:
1. If I'm reading that last guide correctly, the effects of power are `base_value x level_modifier x archetype_modifier`
* Looks like Charclassdata: Classmoddata: ModTable: Melee_damage: goes from 10 to 55, which matches redtomax, but it's negative for some reason? So that value x base_value
* modifiers for other effects are listed, that effects the duration IIRC (and knockback mag since it doesn't have a duration) 

### Enhancements
1. Still need values, enhancement.json maybe?
1. Values do not seem to be recorded anywhere, scale based on level
1. Powers have "BoostsAllowed" value that need to be line up to enhancement types.
1. each power owned has to track total bonuses, so when there is an accuracy check it will pull the power's enhance value

### Power activation
1. the later part of usePower() needs to a separate function
1. Active queue calling usepower instead of directly, on_activate_power will do the queuing part.
1. AOE search within a radius, call that function on valid targets
1. on_activate_power_at_location needs to check for teleports, spawn entities, and AOE 

### Buffs
1. When a buff enters the time queue, add to stats, when the time runs out, reverse the stats
1. Toggles would be a bit more complex
1. Use the modified stats + Enhancement values in checks such as accuracy

### Animations and FX