# Table of Contents

* [angle](e2-docs-angle)
* [array](e2-docs-array)
* [bitwise](e2-docs-bitwise)
* [bone](e2-docs-bone)
* [chat](e2-docs-chat)
* [color](e2-docs-color)
* [compat](e2-docs-compat)
* [complex](e2-docs-complex)
* [console](e2-docs-console)
* [constraint](e2-docs-constraint)
* [core](e2-docs-core)
* [datasignal](e2-docs-datasignal)
* [debug](e2-docs-debug)
* [egpfunctions](e2-docs-egpfunctions)
* [entity](e2-docs-entity)
* [files](e2-docs-files)
* [find](e2-docs-find)
* [gametick](e2-docs-gametick)
* [globalvars](e2-docs-globalvars)
* [hologram](e2-docs-hologram)
* [http](e2-docs-http)
* [matrix](e2-docs-matrix)
* [npc](e2-docs-npc)
* [number](e2-docs-number)
* [player](e2-docs-player)
* [quaternion](e2-docs-quaternion)
* [ranger](e2-docs-ranger)
* [selfaware](e2-docs-selfaware)
* [serialization](e2-docs-serialization)
* [serverinfo](e2-docs-serverinfo)
* [signal](e2-docs-signal)
* [sound](e2-docs-sound)
* [steamidconv](e2-docs-steamidconv)
* [string](e2-docs-string)
* [table](e2-docs-table)
* [timer](e2-docs-timer)
* [unitconv](e2-docs-unitconv)
* [vector](e2-docs-vector)
* [vector2](e2-docs-vector2)
* [weapon](e2-docs-weapon)
* [wirelink](e2-docs-wirelink)
* [custom/camera](e2-docs-custom-camera) (Wire Extras)
* [custom/constraintcore](e2-docs-custom-constraintcore)
* [custom/effects](e2-docs-custom-effects)
* [custom/ftrace](e2-docs-custom-ftrace) (Wire Extras)
* [custom/holoanim](e2-docs-custom-holoanim) (Wire Extras)
* [custom/light](e2-docs-custom-light) (Wire Extras)
* [custom/prop](e2-docs-custom-prop)
* [custom/remoteupload](e2-docs-custom-remoteupload)
* [custom/stcontrol](e2-docs-custom-stcontrol) (Wire Extras)
* [custom/tracesystem](e2-docs-custom-tracesystem) (Wire Extras)
* [custom/wiring](e2-docs-custom-wiring)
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

### propDeleteAll()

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

### ![Number](Type-Number.png "Number") = propCanCreate()

 (1 ops)