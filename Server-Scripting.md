## Script categories

### Map instance

Scripts that are loaded on instance startup, from the given map's directory :
* locations.lua - should contain a definition of a `location_visited` function
* plaques.lua  - should contain a definition of a `plaque_visited` function
When called functions have access to global `client` variable, of type `MapClientSession`. This global is the client session that this invocation is for.
The functions receive a location name hash.

***

Methods available within lua context:

class: `MapClientSession`

methods:
* `admin_chat_message`
* `simple_dialog(string dialog_text)`



