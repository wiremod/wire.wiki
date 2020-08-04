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

# Serverinfo

### ![String](Type-String.png "String") = nil()

Returns the current map name (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the Name of the server (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the IP of the server (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if lan mode is enabled (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the name of the current gamemode (1 ops)

### ![String](Type-String.png "String") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if singleplayer, 0 if multiplayer (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if server is dedicated, 0 if listen (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the number of players currently in the server (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the max number of players allowed in the server (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns gravity (1 ops)

### ![Vector](Type-Vector.png "Vector") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns air density (affects how drag slows down props) (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns how much friction influences props throughout the server (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns how much friction influences props throughout the server (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the speed limit (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the angular speed limit (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the time (in seconds) between each server tick (1 ops)