
Load and use map scenegraph

Persistent NPCs:
+ spawned, positioned and rotated correctly
**note** only static mapping between scene-graph names and npc costumes is provided ( and only for Outbreak map)

Generator based NPC:
+ if given Generator is configured, the NPC/Door/Car etc is spawned at the initial Generator location

Player spawn locations:
+ Players will get spawned at 'NewPlayer" spawn points, acquired from map scenegraph
* `/stuck` command will put player at 'NewPlayer' spawn point



As a small bonus, a NetFx ( struct related to sending visual power
effects ) was added.


MapViewer:
* Properly position root nodes
+ Root (ref) nodes can be toggled on/off now ( double-click )
+ It will now collect properties from all nodes, and display them

Piggtool:
+ now knows where to put files ( data directory ) and can be convinced to put them elsewhere

DBTool:
+ Now supports account creation via: `adduser -l <username> -p <password> -a <access_level>`
+ MySQL support

Bug fixes:

* Fix the missing connection between Entity and map session, closes #380 closes #379
* Physique and height are set from initial data.
* Fix assert failure on multiple attempts of creating character with clashing name, closes #383

