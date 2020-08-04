# Table of Contents

* [angle](angle.md)
* [array](array.md)
* [bitwise](bitwise.md)
* [bone](bone.md)
* [chat](chat.md)
* [color](color.md)
* [compat](compat.md)
* [complex](complex.md)
* [console](console.md)
* [constraint](constraint.md)
* [core](core.md)
* [datasignal](datasignal.md)
* [debug](debug.md)
* [egpfunctions](egpfunctions.md)
* [entity](entity.md)
* [files](files.md)
* [find](find.md)
* [functions](functions.md)
* [gametick](gametick.md)
* [globalvars](globalvars.md)
* [hologram](hologram.md)
* [http](http.md)
* [matrix](matrix.md)
* [npc](npc.md)
* [number](number.md)
* [player](player.md)
* [quaternion](quaternion.md)
* [ranger](ranger.md)
* [selfaware](selfaware.md)
* [serialization](serialization.md)
* [serverinfo](serverinfo.md)
* [signal](signal.md)
* [sound](sound.md)
* [steamidconv](steamidconv.md)
* [strfunc](strfunc.md)
* [string](string.md)
* [table](table.md)
* [timer](timer.md)
* [unitconv](unitconv.md)
* [vector](vector.md)
* [vector2](vector2.md)
* [weapon](weapon.md)
* [wirelink](wirelink.md)
* [custom/camera](custom/camera.md) (Wire Extras)
* [custom/constraintcore](custom/constraintcore.md)
* [custom/effects](custom/effects.md)
* [custom/ftrace](custom/ftrace.md) (Wire Extras)
* [custom/holoanim](custom/holoanim.md) (Wire Extras)
* [custom/light](custom/light.md) (Wire Extras)
* [custom/prop](custom/prop.md)
* [custom/remoteupload](custom/remoteupload.md)
* [custom/stcontrol](custom/stcontrol.md) (Wire Extras)
* [custom/tracesystem](custom/tracesystem.md) (Wire Extras)
* [custom/wiring](custom/wiring.md)
***

# Debug

### ![Number](Type-Number.png "Number") = nil()

Returns whether or not the next print-message will be printed or omitted by antispam (100 ops)

### print(...)

Prints all arguments to the chat area, seperated by a tab. Automatically does toString for you (Can print arrays but not tables). Works just like lua's print (100 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):printDriver(![String](Type-String.png "String") Text)

Posts a string to the chat of Es driver. Returns 1 if the text was printed, 0 if not (100 ops)

### hint(![String](Type-String.png "String") Text)

Displays a hint popup with message S for N seconds (N being clamped between 0.7 and 7) (100 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):hintDriver(![String](Type-String.png "String") Text)

Displays a hint popup to the driver of vehicle E, with message S for N seconds (N being clamped between 0.7 and 7). Same return value as printDriver (100 ops)

### print(![Number](Type-Number.png "Number") Print_type)

Same as print(S), but can make the text show up in different places. N can be one of the following: _HUD_PRINTCENTER, _HUD_PRINTCONSOLE, _HUD_PRINTNOTIFY, _HUD_PRINTTALK (100 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):printDriver(![Number](Type-Number.png "Number") Print_type)

Same as EE:printDriver(S), but can make the text show up in different places. N can be one of the following: _HUD_PRINTCENTER, _HUD_PRINTCONSOLE, _HUD_PRINTNOTIFY, _HUD_PRINTTALK (100 ops)

### printTable(![Array](Type-Array.png "Array") Arr)

Prints an array like the lua function PrintTable does, except to the chat area (100 ops)

### printColor(...)

Works like chat.AddText(...). Parameters can be any amount and combination of numbers, strings, player entities, color vectors (both 3D and 4D) (100 ops)

### printColor(![Array](Type-Array.png "Array") Arr)

Like printColor(...), except taking an array containing all the parameters (100 ops)

### printColorC(...)

Works like MsgC. Parameters can be any amount and combination of numbers, strings, player entities, color vectors (both 3D and 4D) (100 ops)

### printColorC(![Array](Type-Array.png "Array") Arr)

Like printColorC(...), except taking an array containing all the parameters (100 ops)

### ![Entity](Type-Entity.png "Entity"):printColorDriver(... This)

Like printColor but prints to the driver of a specified vehicle (100 ops)

### ![Entity](Type-Entity.png "Entity"):printColorDriver(![Array](Type-Array.png "Array") Arr)

Like printColorDriver but takes an array containing all the parameters (100 ops)