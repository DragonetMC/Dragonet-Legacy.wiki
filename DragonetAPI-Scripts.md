# DragonetAPI Scripts

A DragonetAPI Script (a "DAPIS") is a script (written in the JavaScript language) that can directly interact with the Dragonet server. Hopefully, after some heavy development, this can be similar to the ModPE Mod Scripts for MC:PE, and you could use them interchangeably.

Example:

    function Tick()
    {
        clientMessage("Server Tick!");
    }

Save that code as a file with a `.js` extension and plop it in your `plugins` folder, and the next time you launch Dragonet, `"Server Tick!"` will be printed every tick (`0.05` of a second) in the console.

## Hooks:
* `Tick()` - Called every server tick (twentieth of a second)
* `useItem` - Called whenever an item is used (In Development)
* `destroyBlock` - Called whenever a block is destroyed (In Development)
* `onConnect` - Called whenever a client connects to the server (In Development)


## Functions:
* `clientMessage(str)` - Broadcasts a message (str) to the server
* `addItemInventory(PlayerName, MaterialName, Count)` - Adds an item `MaterialName` to the player `PlayerName`'s inventory (See the List of Material Names page for a list)