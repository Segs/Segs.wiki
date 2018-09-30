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

`MapClientSession.simple_dialog(client, StringToShow)`

> This call shows a simple dialog box with an OK button. `Client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `StringToShow` is a string with the message you want to display.

`MapClientSession.contact_dialog(client, smlxToShow, responsesString, contactHashesString)`
> This call shows the contact dialog box. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. `responsesString` is a string with all the text for the response options at the bottom of the contact dialog box. Separate them with a ','. In the future, we would likely allow a table to be sent with this data.
> `contactHashesString` is a string containing a number to be sent when each response is clicked. So you know what was clicked. Separate them with a ','. In the future, we would likely allow a table to be sent with this data.

`MapClientSession.close_dialog(client)`
> This call closes the open dialog. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`.

`MapClientSession.browser(client, smlxToShow)`
> This call shows a browser dialog box. `client` is an MapClientSession that the server needs to show the message. By default use the current global variable `client`. `smlxToShow` is a string with message the smlx markup CoX uses. Check out the example in the documentation more detail. 

### More info

Check out [https://github.com/segs-community/CoX-Scripts](https://github.com/segs-community/CoX-Scripts) for examples of scripts and scripts made by the community.


