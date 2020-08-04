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

# Custom/camera

### cameraCreate(![Number](Type-Number.png "Number") Index)

 (25 ops)

### cameraCreate(![Number](Type-Number.png "Number") Index)

 (25 ops)

### cameraCreate(![Number](Type-Number.png "Number") Index, ![Vector](Type-Vector.png "Vector") Position)

 (25 ops)

### cameraCreate(![Number](Type-Number.png "Number") Index, ![Vector](Type-Vector.png "Vector") Position, ![Angle](Type-Angle.png "Angle") Ang)

 (25 ops)

### cameraPos(![Number](Type-Number.png "Number") Index)

 (10 ops)

### ![Vector](Type-Vector.png "Vector") = cameraPos(![Number](Type-Number.png "Number") Index)

 (2 ops)

### cameraAng(![Number](Type-Number.png "Number") Index)

 (10 ops)

### ![Angle](Type-Angle.png "Angle") = cameraAng(![Number](Type-Number.png "Number") Index)

 (2 ops)

### cameraToggle(![Number](Type-Number.png "Number") Index)

 (15 ops)

### cameraToggle(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Toggle)

 (20 ops)

### ![Number](Type-Number.png "Number") = cameraToggle(![Number](Type-Number.png "Number") Index)

 (2 ops)

### cameraZoom(![Number](Type-Number.png "Number") Index)

 (15 ops)

### cameraZoom(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Zoom)

 (15 ops)

### ![Number](Type-Number.png "Number") = cameraZoom(![Number](Type-Number.png "Number") Index)

 (2 ops)

### cameraParent(![Number](Type-Number.png "Number") Index)

 (10 ops)

### cameraUnparent(![Number](Type-Number.png "Number") Index)

 (2 ops)

### cameraRemove(![Number](Type-Number.png "Number") Index)

 (10 ops)

### nil()

 (1 ops)

### ![Entity](Type-Entity.png "Entity") = cameraEntity(![Number](Type-Number.png "Number") Index)

 (2 ops)

### ![Number](Type-Number.png "Number") = nil()

 (2 ops)