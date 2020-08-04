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

# Custom/remoteupload

### ![Entity](Type-Entity.png "Entity"):remoteUpload(![String](Type-String.png "String") Filepath)

Uploads the code from your computer to the server (1000 ops)

### ![Entity](Type-Entity.png "Entity"):remoteSetCode(![String](Type-String.png "String") Code)

Sets the E2's code with main file (250 ops)

### ![Entity](Type-Entity.png "Entity"):remoteSetCode(![String](Type-String.png "String") Main)

Sets the E2's code with main file & includes (250 ops)

### ![String](Type-String.png "String") = nil()

Returns the code of the E2 as a string (20 ops)

### ![Table](Type-Table.png "Table") = nil()

Returns a table where indices (keys) are names of included files and entries are their codes (20 ops)