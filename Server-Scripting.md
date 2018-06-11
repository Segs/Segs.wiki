# Script categories

## Map Instance Scripts

When a map instance starts, scripts located within the associated map's directory are loaded. Functions within these scripts have access to a global `client` variable of type `MapClientSession`. This global represents the client session for the specific invocation. 

Currently, two scripts are loaded in this manner:

**locations.lua** - This script must contain a definition for a `location_visited` function. The location_visited function receives a hash indicating the location name. 

**plaques.lua**  - This script must contain a definition for a `plaque_visited` function. The plaque_visited function receives a hash indicating a plaque name. 

### 'Client' Variable

The following methods are available from the MapClientSession class for use in LUA scripts via the global 'client' variable:

**admin_chat_message**

**simple_dialog(string dialog_text)**



