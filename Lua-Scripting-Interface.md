###  Lua Scripting Interface

The server currently supports Lua scripting for dialog windows. This allows for custom messages to be displayed to the client when clicking on plaques, entities and locations.

### Setup

You can tie in your own scripts by simply creating the script files in the `DefaultMapInstances\[ZoneFolder]`.
For example, Outbreak would be `DefaultMapInstances\City_00_01`

Their are 3 scripts that are needed. (**locations.lua**, **entities.lua** and **plaques.lua**)

The server will run the script files when you player loads into the zone and call functions on specific events.
You will need to create the following functions to catch these server events in your scripts.

**locations.lua**

`location_visited = function(id)`
`return ""`
`end`

**entities.lua**

`entity_interact = function(id)`
`return""`
`end`

**plagues.lua**

`plaque_visited = function(id)`
 `return "" end`

You can then use the `id` received from the server to determine what was clicked on and display a message to the player.

### Functions visible to Lua

Here are a list of current functions that are available to call from Lua.

`MapClientSession.simple_dialog(client, string messageToShow)`

> This call shows a simple dialog box with an OK button. `Client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `messageToShow` is a string with the message you want to display.

`MapClientSession.contact_dialog(client, string smlxToShow, table buttons)`
> This call shows the contact dialog box. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. `buttons` is a Lua Table with the string for each button followed by the string for the button value when clicked. 

**Example Buttons Table**
> buttons {
>    button1 ={"Ask about available missions","CONTACTLINK_MISSIONS" },
>    button2 = {"Ask about this contact","CONTACTLINK_ABOUT"},
>    button3 = {"",""},
>    button4 = {"Leave","CONTACTLINK_BYE"}
>  }




`MapClientSession.close_dialog(client)`
> This call closes the open dialog. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`.

`MapClientSession.browser(client, string smlxToShow)`
> This call shows a browser dialog box. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. 

`Character.giveXp(client, int xp)`
> This call gives the character XP. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `xp` is an int with the XP to give.

`Character.giveDebt(client, int debt)`
> This call gives the character debt. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `debt` is an int with the debt to give.

`Character.giveHp(client, float hp)`
> This call gives the character HP. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `hp` is an float with the HP to give.

`Character.giveEnd(client, float end)`
> This call gives the character endurance. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `end` is an float with the endurance to give.

`Character.giveInf(client, int inf)`
> This call gives the character influence. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `inf` is an int with the influence to give.

`Character.giveInsp(client, string inspirationName)`
> This call gives the character influence. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `inspirationName` is an string with the name of the inspiration to give.

`Character.giveEnhancement(client, string enhancementName)`
> This call gives the character influence. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `enhancementName` is an string with the name of the enhancement to give.


### More info

Check out [https://github.com/segs-community/CoX-Scripts](https://github.com/segs-community/CoX-Scripts) for examples of scripts and scripts made by the community.


