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

# Serialization

### ![String](Type-String.png "String") = vonEncode(![Array](Type-Array.png "Array") Data)

Encodes an array into a string using vON (10 ops)

### ![String](Type-String.png "String") = vonEncode(![Table](Type-Table.png "Table") Data)

Encodes a table into a string using vON (10 ops)

### ![Array](Type-Array.png "Array") = vonDecode(![String](Type-String.png "String") Data)

Decodes a string into an array using vON (10 ops)

### ![String](Type-String.png "String") = nil()

Returns the last von error (1 ops)

### ![Table](Type-Table.png "Table") = vonDecodeTable(![String](Type-String.png "String") Data)

Decodes a string into a table using vON (25 ops)

### ![String](Type-String.png "String") = nil()

Returns the last json error (1 ops)

### ![String](Type-String.png "String") = jsonEncode(![Table](Type-Table.png "Table") Data)

Encodes a table into a string using json (50 ops)

### ![String](Type-String.png "String") = jsonEncode(![Table](Type-Table.png "Table") Data)

Encodes a table into a string using json (50 ops)

### ![Table](Type-Table.png "Table") = jsonDecode(![String](Type-String.png "String") Data)

Decodes a string into an array using json (50 ops)