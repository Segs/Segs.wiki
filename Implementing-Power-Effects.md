## Why aren't the powers working in SEGS?
The data we have from the issue 1 client has some of the information about powers, such as the level requirements, endurance cost, etc. What we don't have is the power effects, what the power actually does to the target(s).
## Where can we see what is currently in the power data?
You would need to use a piggtool and a bin converter to turn the data files into a readable format.

## Where can find what is NOT in powers?
 [Archive version of RedToMax's city of data](http://web.archive.org/web/20140821064801/http://tomax.cohtitan.com/data/powers/) has some good info, the power effects are everything on the right. The numbers are locked at level 50 for the archive. Mids has even better detail, but you have to go though the advanced menu to find the power effects for each power.
## Where can we see what is needed by the code?
The section called [StoredAttribMod](https://github.com/Segs/Segs/blob/develop/Projects/CoX/Common/GameData/power_definitions.h), we will want most of that filled out. [Breakdown of what's specifically needed.](https://github.com/Segs/Segs/wiki/Power-Effect-Breakdown)

***
## Things still needed:

### Values scaling by level:
1. The effects of power are `base_value x level_modifier x archetype_modifier`
* Looks like Charclassdata: Classmoddata: ModTable: Melee_damage: goes from 10 to 55, which matches redtomax, but it's negative for some reason? So that value x base_value
* modifiers for other effects are listed, that effects the duration IIRC (and knockback mag since it doesn't have a duration) 

### Enhancements
1. Powers have "BoostsAllowed" value that need to be line up to enhancement types.
1. read base values from power data
1. each power owned has to track total bonuses, so when there is an accuracy check it will pull the power's enhance value, etc.  keep a "parseattrib" for the power, gets recalculated every level
1.   multiply scaling based on level difference / scaling value

### Power queues
1. bool "is actively casting" which prevents movement, counts down the cooldown of the first power in the queue, and then fires it off. When it's not set, and there is a power queued, check for range, and recharge state, and if both true, set the flag.
1. default power checked if queue is empty the same way
1. Auto powers should load when you log in, and when you buy the power (with access to entities in addpower this would be easy).
1. Delayed/ repeat effects (add a queue on targets for effects, calls doeffect directly).

### Buffs + stuff
1. will need to separate out CC since it can have different duration, especially when enhanced. Plus, sleep cancels on damage so that buff would have to go away.
1. this list of [attributes](https://github.com/Segs/Segs/wiki/attributes)
1. Cone limiting targets by an arc.
1. Knockback/repel effects.
1. Damage/defense types used for hit checks and damage calculations.
1. Power data loaded from a file.
1. Spawn powers require basic AI, which is a whole 'nother ball of yarn.

### Animations and FX
waiting on https://github.com/Segs/Segs/pull/674
## More reading:
* [Wiki page on Limits](https://paragonwiki.com/wiki/Limits) 
* [Player made Classes.xls](http://web.archive.org/web/20090321043524/http://home.comcast.net/~ksonnad/classes.xls) - attributes as they change per level, not sure if there's any data we don't have, but it's interesting.
* [Player Guide to Power Data](http://web.archive.org/web/20120904212849/http://boards.cityofheroes.com/showthread.php?p=264636) Numbers and formulas**
