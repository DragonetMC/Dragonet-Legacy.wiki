# DragonetAPI Scripts

## If you build from source, these scripts won't work (we're currently redoing them). 

A DragonetAPI Script (a "DAPIS") is a script (written in the JavaScript language) that can directly interact with the Dragonet server. Hopefully, after some heavy development, this can be similar to the ModPE Mod Scripts for MC:PE, and you could use them interchangeably.

Example:
```javascript
var Server = new ServerAPI(); //'Imports' the ServerAPI

function Tick()
{
    Server.clientMessage("Server Tick!"); //Broacasts "Server Tick!" to the server
}
```
Save that code as a file with a `.js` extension and plop it in your `plugins` folder, and the next time you launch Dragonet, `"Server Tick!"` will be printed every tick (`0.05` of a second) to the server.

## Hooks:
* `Tick()` - Called every server tick (twentieth of a second)
* `useItem(blockX, blockY, blockZ, blockFace, blockName, playerName)` - Called whenever an item is used
* `destroyBlock` - Called whenever a block is destroyed (In Development)
* `onConnect(playerName)` - Called whenever a client connects to the server
* `onQuit(playerName)` - Called whenever a client leaves the server (and was not kicked)
* `onKick(playerName, kickReason)` - Called whenever a player is kicked


## Importable Classes:
* `PlayerAPI` - Can edit player's attributes
* `WorldAPI` - Edit, delete or create new worlds
* `ServerAPI` - Help's maintain the server 
* `ConfigAPI (In development)` - Can create, read, edit, and delete configuration files for DAPIS'
* `PermissionsAPI (In development)` - Manages permissions for the server
* `ScriptAPI (In development)` - Can customize the DragonetAPI for JavaScript by adding new hooks and methods, and calling hooks.

## Functions:
### PlayerAPI
* `kill(player)` - Kills the provided player
* `addItemInventory(player, materialName, Count)` - Adds the specified material to the provided player's inventory
* `clearInventory(player)` - Clears the player's inventory
* `getCurrentWorld(player)` - Gets the player's current world's name

### WorldAPI

### ServerAPI

### ConfigAPI