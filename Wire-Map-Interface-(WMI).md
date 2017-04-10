# The Documentation of the Wire Map Interface (WMI)
## About
First of all let me explain what the Wire Map Interface or in short WMI is.

The WMI is like bridge between the map and Wiremod, it is an entity (`info_wiremapinterface`) that is able to give other entities wire ports.
This point entity is made for the use in the Valve Hammer Editor and is invisible in-game. It supports all popular data types, it is easy to use and it is shipped with Wiremod.

If Wiremod is not installed/loaded, the entity will be not loaded, there will be a message in the console that `info_wiremapinterface` was not found and that it will be ignored. Nothing else will happen the map will be running just fine, beside that you can't use the wire ports of course.

## What you have to know
If you want to use this entities you should know the basics of the Valve Hammer Editor well, that means:
* You have to know how to use the Input/Output system of the editor.
* You have to know how to add entities to the map and how to set them up.
* You have to know what *.fgd-files are and how to use them.
* And of course you have to know how to compile maps, how to build rooms, what the Valve Hammer editor is and how to open and use it.

I can not explain the basics, as the text would just get beyond the scope. If you don't know the above you should learn them first and come back.
Please don't mind my German GUI (Abbrechen/Übernehmen = Cancel/Apply) in the screen shots.

## For server admins
### ConVars
* `sv_wire_mapinterface 1/0` - Activate or deactivate the wire map interface. Default: 1

### Prop protection and Controlling
You can control the use of the WMI by disabling or enabling it using the above ConVar. If you want a per player controlling, you will have to use a prop protection addon.

## For mappers
### The *.fgd-file
Before you can use the WMI in the Hammer Editor you have to load the file `wiremod.fgd` in the editor. You can find it the root folder of your copy of Wiremod. If you can't find it then use [this](https://github.com/wiremod/wire/blob/master/wiremod.fgd). The `wiremod.fgd` requires `garrysmod.fgd`. It is found in the root folder of your Garry's Mod copy.

### The entity properties
If your editor successfully loaded the *.fgd-file and you should be able create a `info_wiremapinterface` entity easily. If you open its properties menu then you should see this:
![Entity properties](http://i.imgur.com/4gCeJH1.png)

This fallowing table explains the key names. The Ns are a numbers.

|Property Name|Key Name|Description|Type|Default Value|
|---|---|---|---|---|
|Name|targetname|The name of the interface entity.|String (entity name)|<none>|
|Wire Entity|M|M|M|M|
|Minimum Trigger Time|M|M|M|M|
|Wire Input N Name|M|M|M|M|
|Wire Input N Type|M|M|M|M|
|Wire Input N Type|M|M|M|M|
|Wire Input N Type|M|M|M|M|
|Wire Input N Type|M|M|M|M|