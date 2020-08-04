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

# Custom/prop

### ![Entity](Type-Entity.png "Entity") = propSpawn(![String](Type-String.png "String") Model)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![Entity](Type-Entity.png "Entity") Template)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![String](Type-String.png "String") Model, ![Vector](Type-Vector.png "Vector") Pos)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![Entity](Type-Entity.png "Entity") Template, ![Vector](Type-Vector.png "Vector") Pos)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![String](Type-String.png "String") Model, ![Angle](Type-Angle.png "Angle") Rot)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![Entity](Type-Entity.png "Entity") Template, ![Angle](Type-Angle.png "Angle") Rot)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![String](Type-String.png "String") Model, ![Vector](Type-Vector.png "Vector") Pos, ![Angle](Type-Angle.png "Angle") Rot)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = propSpawn(![Entity](Type-Entity.png "Entity") Template, ![Vector](Type-Vector.png "Vector") Pos, ![Angle](Type-Angle.png "Angle") Rot)

 (40 ops)

### ![Entity](Type-Entity.png "Entity") = seatSpawn(![String](Type-String.png "String") Model)

 (60 ops)

### ![Entity](Type-Entity.png "Entity") = seatSpawn(![String](Type-String.png "String") Model, ![Vector](Type-Vector.png "Vector") Pos, ![Angle](Type-Angle.png "Angle") Rot)

 (60 ops)

### ![Entity](Type-Entity.png "Entity"):propDelete()

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propBreak()

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):use()

 (10 ops)

### ![Number](Type-Number.png "Number") = ![Table](Type-Table.png "Table"):propDelete()

 (30 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):propDelete()

 (30 ops)

### nil()

 (30 ops)

### ![Entity](Type-Entity.png "Entity"):propManipulate(![Vector](Type-Vector.png "Vector") Pos, ![Angle](Type-Angle.png "Angle") Rot, ![Number](Type-Number.png "Number") Freeze, ![Number](Type-Number.png "Number") Gravity)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propFreeze(![Number](Type-Number.png "Number") Freeze)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propNotSolid(![Number](Type-Number.png "Number") Notsolid)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propDraw(![Number](Type-Number.png "Number") Drawenable)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propShadow(![Number](Type-Number.png "Number") Shadowenable)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propGravity(![Number](Type-Number.png "Number") Gravity)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propDrag(![Number](Type-Number.png "Number") Drag)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propInertia(![Vector](Type-Vector.png "Vector") Inertia)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propSetBuoyancy(![Number](Type-Number.png "Number") Buoyancy)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propSetFriction(![Number](Type-Number.png "Number") Friction)

 (10 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):propGetFriction()

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propSetElasticity(![Number](Type-Number.png "Number") Elasticity)

 (10 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):propGetElasticity()

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propMakePersistent(![Number](Type-Number.png "Number") Persistent)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propPhysicalMaterial(![String](Type-String.png "String") Physprop)

 (10 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):propPhysicalMaterial()

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propSetVelocity(![Vector](Type-Vector.png "Vector") Velocity)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propSetVelocityInstant(![Vector](Type-Vector.png "Vector") Velocity)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):propStatic(![Number](Type-Number.png "Number") Static)

 (10 ops)

### ![Entity](Type-Entity.png "Entity"):reposition(![Vector](Type-Vector.png "Vector") Pos)

 (20 ops)

### ![Entity](Type-Entity.png "Entity"):setPos(![Vector](Type-Vector.png "Vector") Pos)

 (20 ops)

### ![Entity](Type-Entity.png "Entity"):rerotate(![Angle](Type-Angle.png "Angle") Rot)

 (20 ops)

### ![Entity](Type-Entity.png "Entity"):setAng(![Angle](Type-Angle.png "Angle") Rot)

 (20 ops)

### ![Entity](Type-Entity.png "Entity"):parentTo(![Entity](Type-Entity.png "Entity") Target)

 (20 ops)

### ![Entity](Type-Entity.png "Entity"):deparent()

 (5 ops)

### ![Entity](Type-Entity.png "Entity"):parentTo()

 (5 ops)

### propSpawnEffect(![Number](Type-Number.png "Number") On)

 (1 ops)

### propSpawnUndo(![Number](Type-Number.png "Number") On)

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)