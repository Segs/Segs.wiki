Continued from [Implementing-Power-Effects](Implementing-Power-Effects)

## Implimented:
* name: what actual effect the power has. List of [attributes](https://github.com/Segs/Segs/wiki/attributes)
* Target: Some effects targets self, for example the healing in life drain.
* Scale how much effect the power has, multiplied by archetype/level modifiers if applicable. Damage is multiplied by around 50. Most are around 1.0
* Aspect: current/max/strength/resist/absolute ... honestly I don't think we'll use this much. Right now I have absolute healing as raw values, and current healing as percentile. But those could be different names. Or possibly combine with below?
* Type: always AttribModType::Magnitude for powers, duration for enhancements that extend in duration
* Duration: in seconds
* Chance: default is 100%, some powers have bonus effects that sometimes happen
* StackType: most debuffs stack, most buffs replace

## Working on it:
* Attrib: damage type such as lethal, or fire. 
* DisplayAttackerHit/DisplayVictimHit: "you were hit by this power for %1 fire damage!" not sure if we want to use these, or just generate all the text the same.
* Table: Multiplies based on level, such as ranged_damage. "ones" is a table of all ones, for cases where you don't want to scale by level.
* Delay/Period: partially implemented, needs a queue. New feature of my implementation, not only can everything have a delay, but any effect without a duration can happen overtime. For example endurance over time, which wasn't a thing in City of Heroes.
* AllowStrength / AllowResistance: whether it can be buffed or reduced.
* CancelOnMiss/ NearGround: not sure if we need to bother.
* Fx: not sure if these are needed here?

examples in roughly json format:
### `Inherent Powers:`
### `Brawl:`

`"name": "damage", "scale": "0.36", "attrib": "smashing", "table": "melee_damage", "AllowStrength": "yes", "AllowResistance": "yes"`
### `Dark Melee:`
### `Siphon Life:`

`"name": "damage", "scale": "1.96", "attrib": "negative", "table": "melee_damage", "AllowStrength": "yes", "AllowResistance": "yes"`

`"name": "healing", "target": "self", "scale": "2.5", "attrib": "healing", "table": "melee_healing", "AllowStrength": "yes", "AllowResistance": "no"`

`"name": "tohit", "scale": "-5.625", "duration": "10", "stacktype": "stack", "table": "ones", "AllowStrength": "yes", "AllowResistance": "yes"`

