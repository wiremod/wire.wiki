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

# Http

### httpRequest(![String](Type-String.png "String") Url)

Starts a new request (20 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether you can make a new request (delay has been met or previous request timed out) (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether the execution was run because of a completed request (5 ops)

### ![String](Type-String.png "String") = nil()

Returns the data received from the last request (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether the previous request was successful (5 ops)

### ![String](Type-String.png "String") = nil()

Returns the URL of the last request (5 ops)

### ![String](Type-String.png "String") = httpUrlEncode(![String](Type-String.png "String") Data)

Returns formatted string to be placed in the URL (5 ops)

### ![String](Type-String.png "String") = httpUrlDecode(![String](Type-String.png "String") Data)

Returns decoded URL data (5 ops)

### runOnHTTP(![Number](Type-Number.png "Number") Rohttp)

Sets whether to run the expression when a request finishes (5 ops)