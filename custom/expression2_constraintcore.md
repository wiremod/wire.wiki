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

# Custom/constraintcore

### enableConstraintUndo(![Number](Type-Number.png "Number") State)

 (1 ops)

### axis(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2)

 (30 ops)

### axis(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2)

 (30 ops)

### axis(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2, ![Number](Type-Number.png "Number") Friction)

 (30 ops)

### ballsocket(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V)

 (30 ops)

### ballsocket(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V, ![Entity](Type-Entity.png "Entity") Ent2)

 (30 ops)

### ballsocket(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") Mins, ![Vector](Type-Vector.png "Vector") Maxs)

 (30 ops)

### ballsocket(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") Mins, ![Vector](Type-Vector.png "Vector") Maxs, ![Vector](Type-Vector.png "Vector") Frictions)

 (30 ops)

### weldAng(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V)

 (30 ops)

### winch(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2)

 (30 ops)

### hydraulic(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2)

 (30 ops)

### hydraulic(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2, ![Number](Type-Number.png "Number") Constant, ![Number](Type-Number.png "Number") Damping, ![String](Type-String.png "String") Mat, ![Number](Type-Number.png "Number") Width)

 (30 ops)

### hydraulic(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2, ![Number](Type-Number.png "Number") Constant, ![Number](Type-Number.png "Number") Damping, ![Number](Type-Number.png "Number") Rdamping, ![String](Type-String.png "String") Mat, ![Number](Type-Number.png "Number") Width)

 (30 ops)

### rope(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2)

 (30 ops)

### rope(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2, ![Number](Type-Number.png "Number") Addlength, ![Number](Type-Number.png "Number") Width)

 (30 ops)

### rope(![Number](Type-Number.png "Number") Index, ![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2, ![Number](Type-Number.png "Number") Addlength, ![Number](Type-Number.png "Number") Width, ![String](Type-String.png "String") Mat)

 (30 ops)

### ![Entity](Type-Entity.png "Entity"):setLength(![Number](Type-Number.png "Number") Index)

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):setConstant(![Number](Type-Number.png "Number") Index)

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):setConstant(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Constant)

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):setDamping(![Number](Type-Number.png "Number") Index)

 (5 ops)

### slider(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2)

 (30 ops)

### slider(![Entity](Type-Entity.png "Entity") Ent1, ![Vector](Type-Vector.png "Vector") V1, ![Entity](Type-Entity.png "Entity") Ent2, ![Vector](Type-Vector.png "Vector") V2)

 (30 ops)

### noCollide(![Entity](Type-Entity.png "Entity") Ent1)

 (30 ops)

### noCollideAll(![Entity](Type-Entity.png "Entity") Ent)

 (30 ops)

### weld(![Entity](Type-Entity.png "Entity") Ent1)

 (30 ops)

### ![Entity](Type-Entity.png "Entity"):constraintBreak()

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):constraintBreak(![Entity](Type-Entity.png "Entity") Ent2)

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):constraintBreak(![String](Type-String.png "String") Type)

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):constraintBreak(![String](Type-String.png "String") Type)

 (5 ops)