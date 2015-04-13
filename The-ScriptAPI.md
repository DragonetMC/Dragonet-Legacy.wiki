# The Dragonet ScriptAPI

## What is it?
The ScriptAPI is a JavaScript class (like the ServerAPI or the ConfigAPI) that allows you to send messages and information to other scripts by creating custom functions and methods.

## Okay, so how do I use it?
It's easy! First, you have to make your ScriptAPI instance. Simply put the following at the top of your script:
```javascript
var Scripts = new ScriptAPI();
```
Of course, you don't have to name it Scripts, but all our examples assume that you have.
From here, there are 2 methods of communication - through functions and methods. Here's how they work:

### Contacting other scripts (Creating a custom function)
So, you know what a function is, right? One of these:
```javascript
function Tick() {
    //Do stuff here
}
```
Using the ScriptAPI, you can actually make your own functions and run them on demand from within your script. No setup is required; simply run the trigger and all other scripts implementing that function will be called. So, say we have a chat filter script and we want other scripts to know that we blocked a message. Here's how we'd do it:

*Note: In these examples, we assume your ScriptAPI object is named "Scripts"*

**Your script (Script A)**
```javascript
//This can be at any point in your script. For our example, it's in the section where the message is blocked.
Scripts.callCustomFunction("myScript_chatBlocked");
//You don't have to put your plugin name in the function, but it's recommended to avoid conflicts.
```

**Other scripts (Script B)**
```javascript
function myScript_chatBlocked() {
    //Do stuff here. How about...
    Server.clientMessage("Chat was blocked!");
}
```
That's it! Now, whenever script A blocks a piece of chat, it'll run the function "chatBlocked" in all other scripts that implement it.

### Allowing other scripts to contact you
That's all good, but what if you want the communication to go the other way? Sure, the other script could just use callCustomFunction, but imagine there was a script C that also implements this function. Such a script would be called as well. While this is perfectly fine in some situations, in others you need a little extra security. This is where custom methods come in.

Back to our hypothetical chat filter, say you want other plugins to be able to temporarily disable the filter. Of course, you don't want other plugins to know when this happens, as they could immediately change it back. So, you need a custom method.

*Note: In these examples, we assume your ScriptAPI object is named "Scripts", and your UID variable is called "UID"*

**Your script (Script A)**
```javascript
//This section must be present in your script, and it must be in the postInit section
function postInit() {
    Scripts.addMethod("myScript_disableFilter", "disableFilter_handle", UID);
    //Syntax: ("method other scripts will call", "method that will be called when this happens", UID)
    //You don't have to put your plugin name in the method, but it's recommended to avoid conflicts.
}
function disableFilter_handle() {
    //Disable the filter here, however your script does that.
    filterEnabled = false;
}
```

**Other scripts (Script B)**
```javascript
//This can be anywhere in the script
Scripts.callCustomMethod("myScript_disableFilter");
```

And there you have it! Script B can now send a message to script A that only script A will receive.

## Conclusion
The ScriptAPI can really help you to add interactivity and expandability to your script, by allowing other scripts to work with yours.

## Other Stuff
[Original PR with differently worded explanation](https://github.com/DragonetMC/Dragonet/pull/34)

### Coming soon!~
 - The ability to pass variables while running custom methods and functions

Written by Ash. Damn, this took ages.