###  Lua Scripting Interface

SEGS supports Lua scripting for Dialog windows, Player stats, Contacts, Tasks, Clues, Souvenirs, creating NPCs, Timers and more.

### Setup

There are 4 script files created for a zone and 1 global script that is always loaded. **Global.Lua** is the global script that contains helper methods and some notes for creating scripts. 

**Script file locations** <br>
The script files for each zone are contained in `DefaultMapInstances/[zoneFolder]`. <br>
Outbreak would be `DefaultMapInstances\City_00_01`

**locations.lua** <br>
This script is called when clicking on predefined locations in the map. <br>

`location_visited = function(name, coordinates)` <br>
`return ""` <br> 
`end`<br> 

location_visited lets you know the `name` and `coordinates`(vec3) of the location just clicked on. 

**entities.lua** <br>
This script is called when interacting with an object, a player connects, an Npc is added by the scripting engine, when a dialog button is pressed, when a contact is called and when a player clicks the "ok" button on the revive screen. <br>

`function player_connected(id)`<br>
`return""`<br>
`end`<br>

player_connected will let you know the entity Id of the player that just connected.

`function npc_added(id)`<br>
`return""`<br>
`end` <br>

npc_added will let you know the entity Id of the npc the scripting engine just spawned.

`entity_interact = function(id)` <br>
`return""`<br>
`end` <br>

entity_interact lets you know the entity Id of the entity the player just clicked on

`contact_call = function(contactIndex)` <br>
`return""` <br>
`end` <br>

contact_call lets you know the index of the contact from the player's contact list that was just called.

`revive_ok = function(id)` <br>
`return""` <br>
`end` <br>

revive_ok lets you know when the player click "OK" on the defeated menu.

**plaques.lua**

This script is called when a player clicks on the various plaques and locations in the map. <br>

`plaque_visited = function(name, loc)` <br>
`return""` <br>
`end` <br>

plaque_visited lets you know the name and location (vec3) of the plaque clicked on.

**contacts.lua**

This script is used for loading custom contacts/story arcs for this zone.
It currently holds a `contactsForZone` table which will hold all the contacts for this zone and the `include_lua("scriptName.lua")`'s to load custom contacts for the zone.

**Adding scripts**

To add your custom scripts you'll need to copy the script file to the correct folder for that zone and use the `include_lua("scriptName.lua")` function in **contacts.lua**. <br>

 printDebug('Loading contacts.lua...') <br>
 contactsForZone = {} <br>
 -- Contact Scripts <br>
**include_lua('luaBot.lua')** <br>
 -- End Contact scripts <br>
 printDebug('Finished Loading contacts.lua') <br>


### Functions visible to Lua

Here are a list of current functions that are available to call from Lua.

**MapInstance**

`MapInstance.AddNpc(string npc_definition, vec3 location, vec3 orientation, int variation, string npc_name)`
> Adds an NPC to the current map. `Npc_definition` uses the name of the model defined in the client data. `Location` is the vec3 on the map to spawn the npc. `Orientation` sets the direction the NPC is facing. The Vec3 for orientation only uses the Y axis and is in radians. vec3.new(0, 3.14) has the NPC face North. `Variation` sets the model's costume. Default to 1. `Npc_name` is the name the player will see when clicking on the NPC.

`MapInstance.RemoveNpc(int entityIdx)`
> Removes the NPC from the current map with the matching `EntityIdx`

`MapInstance.NpcMessage(string channel, int entityIdx, string message)`
> Makes an NPC say something in chat. `Channel` is the chat channel to send the message. `EntityIdx` is the id of the entity to say message. `Message` is the message to say in chat.

`MapInstance.SetOnTickCallback(int entityIdx, function(int64, int64, int64) callback)`
> Sets callback function to call for a timer. `EntityIdx` is the entity id to store on the timer.
`Callback` is the function for the server to call on each tick (sec). (StartTime, Diff, CurrentTime) All in seconds.

`MapInstance.StartTimer(int entityIdx)`
> Starts the timer with this `entityIdx`.

`MapInstance.StopTimer(int entityIdx)`
> Stops the timer with this `entityIdx`.

`MapInstance.ClearTimer(int entityIdx)`
> Removes the timer with this `entityIdx`


**MapClientSession**

`MapClientSession.MapMenu()`
> This opens the mapmenu for the player.

`MapClientSession.SendFloatingInfo(int message_type)
> Sends the client the corresponding floating info. 
0. FloatNotEnoughEndurance
1. FloatOutOfRange
2. FloatRecharging
3. FloatNoEndurance
4. FloatLeveled
5. FloatFoundClue
6. FloatFoundEnhancement
7. FloatFoundInspiration
8. FloatMissionComplete
9. FloatTaskForceComplete
10. FloatMissionFailed

`MapClientSession.ForceEntityLocation(int entityIdx, vec3 location, vec3 orientation)`
> Sets an entity's location and orientation. `EntityId` is the id of the entity. `Location` is the vec3 to move to. `Orientation` is the vec3 to face. the Vec3 only uses the Y axis and is in radians. vec3.new(0, 3.14, 0) has the entity face North.

`MapClientSession.SetNpcStore(int entityIdx, string store_name, int item_count)`
> Adds a store to an NPC. `EntityIdx` is the entity to become a store. `Store_name` uses the defined store names in the client. `Item_count` sets how many of each item are available to sell. Default to a high number. 100+

`MapClientSession.OpenStore(int entityIdx)`
> Opens the store for this entity.

`MapClientSession.SendInfoMessage(int channel, string message)`
> Sends a message to the chat on the specified channel. `Channel` is the int for that channel. `Message` is the message to send to that channel.

0. Combat
1. Damage
2. Server
3. Npc
4. Villian
5. Regular
6. Tell/Private
7. Group/Team
8. SuperGroup
9. Local
10. Shout
11. Request
12. Friendlist
13. Admin
14. User Errors
15. Debug Info
16. Emotes
17. General CHAT

`MapClientSession.DeveloperConsoleOutput(string message)`
> Sends a message to the external developer console. This console can be viewed by launching the client with -console command

`MapClientSession.ClientConsoleOutput(string message)`
> Sends a message to the clients console. This console can be viewed by pressing tilde ~

`MapClientSession.Simple_dialog(string messageToShow)`
> Shows a simple dialog box with an OK button. `messageToShow` is a string with the message you want to display.

`MapClientSession.Contact_dialog(string smlxToShow, table buttons)`
> Shows the contact dialog box. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. `buttons` is a Lua Table with the string for each button followed by the string for the button value when clicked. 

**Example**
> local contactDialog = { <br>
>     message = "Hello World!", <br>
>     buttons = { <br>
>         button01 = {"Hello","CONTACTLINK_HELLO"}, <br>
>         button02 = {"", ""}, <br>
>         button03 = {"Leave","CONTACTLINK_BYE"}, <br>
>     } <br>
> } <br> 

`MapClientSession.Close_dialog()`
> Closes the open dialog.

`MapClientSession.Browser(string smlxToShow)`
> Shows a browser dialog box. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. 

**Player**

`Player.GiveXp(int xp)`
> Gives the player's XP. `xp` is an int with the XP to give.

`Player.SetXp(int xp)`
> Sets the player's XP. `xp` is an int with the XP to set to.

`Player.GiveDebt(int debt)`
> Gives the player's debt. `debt` is an int with the debt to give.

`Player.SetDebt(int debt)`
> Sets the player's debt. `debt` is an int with the debt to set to.

`Player.GiveHp(float hp)`
> Gives the player's HP. `hp` is an float with the HP to give.

`Player.SetHp(float hp)`
> Sets the player's HP. `hp` is an float with the HP to set to.

`Player.GiveEnd(float end)`
> Gives the player's endurance. `end` is an float with the endurance to give.

`Player.SetEnd(float end)`
> Sets the player's endurance. `end` is an float with the endurance to set to.

`Player.GiveInf(int inf)`
> Gives the player's influence. `inf` is an int with the influence to give.

`Player.SetInf(int inf)`
> Sets the player's influence. `inf` is an int with the influence to set to.

`Player.GiveInsp(string inspirationName)`
> Gives the player an inspration. `inspirationName` is an string with the name of the inspiration to give.

`Player.GiveEnhancement(string enhancementName)`
> Gives the Playerinfluence. `enhancementName` is an string with the name of the enhancement to give.

`Player.GiveTempPower(string tempPowerName)`
> Gives the player a temp power. `tempPowerName` is an string with the name of the temp power to give.

`Player.Revive(int reviveLevel)`
> Revives the player to the entered level. 

1. Awaken
2. Bounce back
3. Restoration
4. Immortal recovery
5. Regen revive
6. Full

`Player.LevelUp()`
> Opens the levelup screen if the player has reached a new level.

`Player.OpentTitleMenu()`
> Opens the title menu for the player to choose a new tityl

`Player.SendFloatingDamage(int entityIdx int amount)`
> Shows the floating damage number over an entity. `EntityIdx` is the id of the entity to show the number. Amount is the number to show.

'Player.FaceEntity(int entityIdx)`
> Makes the player face the entity with that entityId.

'Player.FaceLocation(vec3 location)`
> Makes the player face the location given.

`Player.SetActiveDialogCallback(function(int id) callback)`
> Sets the call back function to be called when the player clicks on the bottom buttons in contact dialogs.
The function will receive the `id` of the button pressed.

**Contacts**

`Contact.new()`
> Returns an empty contact object.

Example of set object: 
> local contact = Contact.new(); <br>
> contact.name = "LuaBot"; <br>
> contact.currentStanding = 0; <br>
> contact.notifyPlayer = true; <br>
> contact.npcId = 1144; <br>
> contact.hasLocation = true; <br>
> contact.taskIndex = 0; <br>
> contact.locationDescription = "Outbreak"; <br>
> contact.location = Destination.new(); <br> 
> contact.location.location = vec3.new(-90, 0, 170); <br>
> contact.location.name = "Outbreak";<br>
> contact.location.mapName =  "Outbreak"; <br>
> contact.confidantThreshold = 2; <br>
> contact.friendThreshold = 4; <br>
> contact.completeThreshold = 6; <br>
> contact.canUseCell = false; <br>
> contact.dialogScreenIdx = 1; <br>

`Player.AddUpdateContact(Contact contact)`
> Adds the sent contact to the player's contact list. If the contact exists, it updates the stored contact to match the once sent.

`Player.RemoveContact(Contact contact)`
> Removes the contact from the player's list of contacts if it exists.

**Contacts Helpers**
`Contacts.SpawnContacts(string zoneName)`
> This will spawn entities listed in 'contactsForZone' where the 'spawned' flag is false.

`Contacts.ParseContactButton(int id)`
> This returns the button name for the button id received.

`Contacts.SpawnedContact(int id)`
> This function updates the spawned entity's object in the `contactsForZone` table with its entityId and set its spawned flag to true. It will also set the entity's store up if the `isStore` flag is true in `contactsForZone`. This should be called in entities.lua's `npc_added` function. 

`Contacts.SetContactDialogsWithHeroName(string name)`
> This will add the player's name to the contact dialogs created in the entity's `contactsForZone` table . It will call that entity's `createContactDialogsWithHeroName(string name)` so you can customize those dialogs.

`Contacts.OpenContactDialog(int entityId)`
> This will call the entity's `startDialogs()` function to display the correct 1st dialog message. It searches the `contactsForZone` table to find the entity with the matching entityId.

`Contacts.ContactAvilable(contact)` Future
> This would check if the current player's level is high enough to interact with this entity.

'Contacts.FindContactByName(string name)`
> This will return the Contact object for the Contact that matches the name given. If no match is found, it will return false.

`Contacts.FindContactByNpcId(int npcId)`
> This will return the Contact object for the Contact that matches the npcId given. If no match is found, it will return false.

`Contacts.FindLocationByName(string locationName)`
> This will return the location of contact with the location name in their `locations` table. This searches the `contactsForZone` table's children for a `locations` table with that location name in it.

**Tasks**

`Task.new()`
> Returns an empty task object

Example of set object: 
> local task = Task.new(); <br>
> task.dbId = 1; <br>
> task.taskIdx = 0; -- Match contact index to show on correct contact in contact list <br>
> task.description = "Talk with LuaBot"; <br>
> task.owner = "LuaBot"; <br>
> task.detail = "LuaBot Task testing detail........"; <br>
> task.state = ""; <br>
> task.inProgressMaybe = true; <br>
> task.isComplete = false; <br>
> task.isAbandoned = false; <br>
> task.finishTime = 0; <br>
> task.unknownInt1 = 1; <br>
> task.unknownInt2 = 1; <br>
> task.hasLocation = true; <br>
> task.boardTrain = false; <br>
> task.location = Destination.new(); <br>
> task.location.location = vec3.new(20, 0, 586); <br>
> task.location.name  = "Outbreak"; <br>
> task.location.mapName = "Outbreak"; <br>

**Task Helpers**

`Tasks.FindTaskByTaskIdx(int idx)`
> This will return the Task at the given index. It the task is not found, it will return false.

`Tasks.UpdateTasksForZone(string zoneName)`
> This will update a player's task list so all tasks not in that zone show "Board train" when selected. If the task is in that zone, you'll see the task location when selected.


**Clues**
`Clue.new()`
> Returns an empty Clue object

Example of set object:
> local clue = Clue.new(); <br>
> clue.name = "LuaBot Test Clue"; <br>
> clue.displayName = "LuaBot Clue"; <br>
> clue.detail = "Test clue from LuaBot"; <br>
> clue.iconFile = "icon"; -- Client file name? <br>

`Player.AddClue(Clue clue)`
> Adds this clue to the players clue list.

`Player.RemoveClue(Clue clue)`
> Removes this clue from the clue list

**Souvenirs**

`Souvenir.New()`
> Returns empty Souvenir object.

Example of set object
> local souvenir = Souvenir.new(); <br>
> souvenir.name = "LuaBot souvenir"; <br>
> souvenir.description = "A Souvenir from LuaBot"; <br>
> souvenir.icon = "icon"; -- unknown? <br>

`Player.AddSouvenir(Souvenir souvenir)`
> Adds this souvenir to the players souvenir list.

`Player.RemoveSouvenir(Souvenir souvenir)`
> Removes this souvenir to the players souvenir list.

**Statistics**

`Player.AddHideAndSeekPoint(int points)`
> Adds points to the players Hide and seek point count

`RelayRaceResult.new()`
> Returns an empty RelayRaceResult object

Example of used object
> local raceResult = RelayRaceResult.new(); <br>
> raceResult.segment = 1;<br>
> raceResult.lastTime = 60; - Time in seconds.<br>
> **"raceResult.bestTime" ** this is set by the server. <br>

`Player.AddRelayRaceResult(RelayRaceResult raceResult)`
> Adds/Updates the players result for this section of the race.

`Player.GetRelayRaceResult(int segment)`
> Returns the RelayRaceResult for this segment.

**Helper Functions**

`printDebug(string message)` <br>
> This sends a message to log in SEGS scripting log.

`DeepCopy(object)`
> This returns a copy of an object

`SecondsToClock(int seconds)`
> This returns a string of HH:MM:SS

`round(num, int decimalPlaces)`
> This returns a number rounded to the number of decimal places provided.

`rountToString(num, int decimalPlaces)`
> This returns a string of the number rounded to the number of decimal places provided.

### More info

Check out [https://github.com/segs-community/CoX-Scripts](https://github.com/segs-community/CoX-Scripts) for examples of scripts and scripts made by the community.
