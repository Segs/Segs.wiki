## Summary
This page aims to be definitive, but due to the quickly changing nature of this project, may never be fully accurate or complete.

### Wishlist and Features to Complete
Please reference our Issue Queue for a list of the latest enhancements and bugs. Here are some useful links:
- [[Meta] Future Server Features (and Opcodes to implement) #706](https://github.com/Segs/Segs/issues/706)
- [Issues labeled `bug`](https://github.com/Segs/Segs/labels/bug)
- [Issues labeled `good first issue`](https://github.com/Segs/Segs/labels/good%20first%20issue)
- [Issues labeled `enhancement`](https://github.com/Segs/Segs/labels/enhancement)
- [Issues labeled `wishlist`](https://github.com/Segs/Segs/labels/wishlist)

## Current Features of [v0.7 TBD](https://github.com/Segs/Segs/milestone/10) 
[Complete Feature List](https://github.com/Segs/Segs/milestone/10?closed=1)
- [x] Blimps, Monorails, Cars, and Pedestrians #74 -- for now we can spawn them, and worry about making them move later. - Implemented in: [#683](https://github.com/Segs/Segs/pull/683)
- [x] Additional Lua hooks 
- [x] Further code cleanups and optimizations

#### Clues and Souvenirs -- Implemented in: [#680](https://github.com/Segs/Segs/pull/680)
- [x] Clue List (pkt 70)
- [x] Souvenir/Clue Headers (pkt 71)
- [x] Souvenir/Clue Details (pkt 72)

#### Tailor and Multiple Costumes -- Implemented in: [#658](https://github.com/Segs/Segs/pull/658)
- [x] Tailor Window (pkt 88)
- [x] Multiple Costumes and Costume Slots

#### Supergroup -- Implemented in: [#549](https://github.com/Segs/Segs/pull/549) [_In Progress_]
- [x] Supergroup Offer (pkt 29)
- [x] Supergroup Create (pkt 30)
- [x] Supergroup Costume (pkt 31)
- [x] Register Supergroup (pkt 74)

## Features of [v0.6 Outbreak](https://github.com/Segs/Segs/releases/latest)
[Complete Feature List](https://github.com/Segs/Segs/milestone/9?closed=1)
- [x] Inspiration tray and enhancement tray
- [x] Inspiration tray size changes based on level
- [x] DEF, HP, and END inspirations now do their thing
- [x] Preliminary PowerSet Support
- [x] AFK warnings and auto logout, time customizable
- [x] Contact dialog from LUA
- [x] Added calls from C++ into lua for entity_interact and on_dialog_button
- [x] Leveling from command and gaining exp, which unlocks powers and increases HP
- [x] Hit point regeneration and Endurance recovery
- [x] Improvements to movement
- [x] Improvements to SEGSAdmin
- [x] Emails (partially)
- [x] Zone Transfers -- Implemented in [#527](https://github.com/Segs/Segs/pull/527) 
- [x] Door Message (packet 16) -- Implemented in [#562](https://github.com/Segs/Segs/pull/562) 
- [x] TimeUpdate (pkt 48) -- Implemented in: [#581](https://github.com/Segs/Segs/pull/581) 
- [x] Dead No Gurney message (pkt 51) -- Implemented in [#531](https://github.com/Segs/Segs/pull/531)
- [x] Enable Control Log (pkt 60) -- Implemented in: [#581](https://github.com/Segs/Segs/pull/581) 
- [x] Show owned Buffs under HP -- Implemented in: [#598](https://github.com/Segs/Segs/pull/598)
- [x] Send Waypoint (packet 23) -- Implemented in: [#596](https://github.com/Segs/Segs/pull/596)
- [x] Added: GameData now loads up fx infos
- [x] Added: FxInfos are properly recorded in indexed string table ( client requires the string index to produce power effects )
- [x] Fixed: binConverter output is less verbose for serialized QByteArray strings
- [x] Fixed: When a new SceneGraph is loaded, PrefabStore entries are properly marked as not loaded.
- [x] Fixed: SceneNode::name should have had it's name set from non-lowercased value
- [x] Additional Lua hooks
- [x] Lots of code cleanups and optimizations

#### FaceEntity/Location -- Implemented in [#537](https://github.com/Segs/Segs/pull/537)
- [x] Face Entity (pkt 54)
- [x] Face Location (pkt 55)

#### Browser -- Implemented in: [#571](https://github.com/Segs/Segs/pull/571)
- [x] Browser Text (pkt 76)
- [x] Browser Close (pkt 77) 

#### Door Animations -- Implemented in: [#636](https://github.com/Segs/Segs/pull/636)
- [x] Door Animation Start (pkt 52)
- [x] Door Animation Exit (pkt 53)

#### Trade  -- Implemented in: [#521](https://github.com/Segs/Segs/pull/521)
Trade between players of enhancements, inspirations and inf! 
- [x] Trade Offer (pkt 32)
- [x] Trade Init (pkt 33)
- [x] Trade Cancel (pkt 34)
- [x] Trade Update (pkt 35)
- [x] Trade Success (pkt 36)

#### Contact Dialogs  -- Implemented in: [#594](https://github.com/Segs/Segs/pull/594) 
- [x] Contact Dialog (pkt 39)
- [x] Contact Dialog Close (pkt 40)
- [x] Contact Dialog OK (pkt 41)
- [x] Contact Dialog Yes/No (pkt 42)

#### Contact List -- Implemented in: [#643](https://github.com/Segs/Segs/pull/643)
- [x] Contact List (pkt 43)
- [x] Contact Select (pkt 44)

#### Tasks -- Implemented in: [#643](https://github.com/Segs/Segs/pull/643)
- [x] Task Status List (pkt 45)
- [x] Task Select (pkt 46)
- [x] Task Status List Remove Teammates (pkt 47)
- [x] Task Detail (pkt 75)

#### Powers
- [x] Grant Starting Powers
- [x] Grant Inherent Powers
- [x] Grant Temporary Powers at Creation (required by client)
- [x] Grant Starting Inspirations
- [x] Load/Save to Database, includes Powers Tray, Enhancements, Inspirations, Owned Powers
- [x] Handle Using/Moving/Trashing Inspirations, Enhancements, Powers
- [x] Handle Adding new Powers
- [x] Combining, Slotting, and Trashing Enhancements
- [x] Allow starting powers to be configured via settings.cfg
- [x] Allow starting inspirations to be configured via settings.cfg
- [x] Optimize vInspirations per [#524](https://github.com/Segs/Segs/pull/524)
- [x] Properly handle `$$` in commands sent to server (split to new command)
- [x] Fix Powers Template to use pointer to global data instead - implemented in [#526](https://github.com/Segs/Segs/pull/526)
- [x] Fully handle Leveling Up and awarding new powers/etc. -- implemented in [#598](https://github.com/Segs/Segs/pull/598)
- [x] Properly consider PowerType from m_power_tpl when using powers -- implemented in [#599](https://github.com/Segs/Segs/pull/599)
- [x] Properly consider Range from m_power_tpl when using powers -- implemented in [#599](https://github.com/Segs/Segs/pull/599)
- [x] Properly consider TargetTypes allowed from m_power_tpl when using powers -- implemented in [#599](https://github.com/Segs/Segs/pull/599)
- [x] Active Powers Queue -- in [#598](https://github.com/Segs/Segs/pull/598)
- [x] Recharge Timers -- in [#598](https://github.com/Segs/Segs/pull/598)
- [x] Merge [#495](https://github.com/Segs/Segs/pull/495) for preliminary powers support!
- [x] This issue should be added to [#519](https://github.com/Segs/Segs/pull/519)
- [x] Fix Powers Template to use pointer to global data instead [#526](https://github.com/Segs/Segs/pull/526)
- [x] Optimize vInspirations [#524](https://github.com/Segs/Segs/pull/524)
- [x] Recover End and HP over time (Recovery and Regeneration) -- in [#598](https://github.com/Segs/Segs/pull/598)
- [x] Stance Mode (needs research; this changes on power use) -- in [#615](https://github.com/Segs/Segs/pull/615) 

## Features of [v0.5 The Unsilencer](https://github.com/Segs/Segs/releases/tag/v0.5.0)
- [x] Login and AuthServer
- [x] Character Creation
- [x] Chat System
- [x] Preliminary NPC Spawns
- [x] SEGSAdmin for easier server setup

## Future Updates
- [ ] AI
- [ ] Combat
- [ ] Missions
- [ ] More server tools
- [ ] and sooo much more!

## Much later
- [ ] Custom Client
- [ ] All content from issue 2-24, including villains, other powersets, etc