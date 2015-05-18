# DragonetAPI Scripts

A DragonetAPI Script (a "DAPIS") is a script (written in the JavaScript language) that can directly interact with the Dragonet server. Hopefully, after some heavy development, this can be similar to the ModPE Mod Scripts for MC:PE, and you could use them interchangeably. And each plugin can be treated like a normal `Bukkit` plugin which means you can call all the Bukkit APIs with ease. 

Example:
```javascript
var this_script;
var Server = new ServerAPI(); //'Imports' the ServerAPI
function onLoad(script){
    this_script = script; //Save this script's Bukkit Plugin instance. 
}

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
* `onCommand(CommandSender sender, String cmdLabel, String alias, String[] args)` - Called when someone issues a command registered to the Bukkit server by the script. 
* `onLoad(Script currentScript)`, `onEnable()`, `onDisable()` - The same methods provided by Bukkit plugin interface. But one different is that onLoad method has one parameter which represents current script. It extends Bukkit's Plugin interface so it can be used for registering commands, etc. You may need to save this variable for further usage. 

# Example: Registering your own command:
```
var sapi = new ScriptAPI();
var script;
function onLoad(currentScript){
    script = currentScript;
}
function onEnable(){
    sapi.registerCommand(script, "mycommand");
}
function onCommand(sender, cmd, alias, args){
    if(cmd.equals("mycommand")){ //cmd is a Java String so we use this way to check equation. 
        server.sendMessage("Her you called the command '" + cmd + "'. ");
    }
}
```

## Importable Classes:
* `PlayerAPI` - Can edit player's attributes
* `WorldAPI` - Edit, delete or create new worlds
* `ServerAPI` - Help's maintain the server 
* `ConfigAPI (In development)` - Can create, read, edit, and delete configuration files for DAPIS'
* `PermissionsAPI (In development)` - Manages permissions for the server
* [`ScriptAPI`](https://github.com/DragonetMC/Dragonet/wiki/The-ScriptAPI) - Can customize the DragonetAPI for JavaScript by adding new hooks and methods, and calling hooks.

## Functions:
### PlayerAPI
* `kill(player)` - Kills the provided player
* `addItemInventory(player, materialName, Count)` - Adds the specified material to the provided player's inventory
* `clearInventory(player)` - Clears the player's inventory
* `getCurrentWorld(player)` - Gets the player's current world's name
* `setHealth(player, health)` - Sets the player `player`'s health to the double `health`
* `getHealth(player)` - Returns the player `player`'s health in a double
* `getX(player)` - Returns the player `player`'s X coord
* `getY(player)` - Returns the player `player`'s Y coord
* `getZ(player)` - Returns the player `player`'s Z coord

### WorldAPI
* `setArea(worldName, x1, y1, z1, x2, y2, z2, materialName, tileData)` - Sets the area inside the coords provided in the world `worldName` to `materialName` with the data of `tileData`
* `setBlock(worldName, x, y, z, materialName, tileData)` - Sets the block at the specified coords in the world `worldName` to `materialName` with the data of `tileData`
* `dropItem(worldName, x, y, z, materialName, Count)` - Drops an item of the type `materialName` at the specified coords
* `getBlockAt(worldName, x, y, z)` - Returns the block at the specified coords

### ServerAPI
* `banPlayer(player, reason)` - Bans the player `player` for the reason `reason`
* `clientMessage(message)` - Broadcasts the message `message` to the server
* `disconnectPlayer(player, message)` - Kicks the player `player` with the reason `message`
* `getName()` - Returns the server's name (in the server.properties file)
* `runConsoleCommand(command)` - Runs the specified command `command` (the '/' **cannot** be used before the command)
* `stop(msg)` - Kicks everyone on the server with the reason `msg` and stops the server
* `getServer()` - Returns the server
* `getPlugins()` - Returns an array containing all of the enabled plugins (**not** scripts)
* `logMessage(message, type)`- Logs the message `message` to the server's console. Can be a `debug`, `error`, `trace`, `warn` or `info` message.

### ConfigAPI
* `create(config)` - Creates a new directory in the 'plugins' folder with the name `config` and creates a .yml file with the same name
* `exists(config)` - Returns `true` or `false` depending on if the specified config file `config` (don't use the .yml   extension) exists
* `readEntry(config, entry)` - Returns the value of the entry `entry` in the config file `config` or, if the entry does not exist, "EMPTY_NODE"

### ScriptAPI
The ScriptAPI's documentation is located [here](https://github.com/DragonetMC/Dragonet/wiki/The-ScriptAPI).