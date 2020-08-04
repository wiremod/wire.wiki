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

# Custom/wiring

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):createWire(![Entity](Type-Entity.png "Entity") Ent2, ![String](Type-String.png "String") Inputname)

 (30 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):createWire(![Entity](Type-Entity.png "Entity") Ent2, ![String](Type-String.png "String") Inputname, ![String](Type-String.png "String") Outputname, ![Number](Type-Number.png "Number") Width, ![Vector](Type-Vector.png "Vector") Color)

 (30 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):deleteWire(![String](Type-String.png "String") Inputname)

 (30 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):getWireInputs()

 (10 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):getWireOutputs()

 (10 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Entity](Type-Entity.png "Entity"):wirelink()

 (5 ops)