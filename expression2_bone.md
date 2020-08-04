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

# Bone

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Bone](Type-Bone.png "Bone") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Bone](Type-Bone.png "Bone") = ![Entity](Type-Entity.png "Entity"):bone(![Number](Type-Number.png "Number") Index)

Returns Es Nth bone (3 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):bones()

Returns an array containing all of Es bones. This array's first element has the index 0! (3 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):boneCount()

Returns Es number of bones (3 ops)

### ![Bone](Type-Bone.png "Bone") = nil()

Returns an invalid bone (1 ops)

### ![Entity](Type-Entity.png "Entity") = ![Bone](Type-Bone.png "Bone"):entity()

Returns the entity B belongs to (1 ops)

### ![Number](Type-Number.png "Number") = ![Bone](Type-Bone.png "Bone"):index()

Returns Bs index in the entity it belongs to. Returns -1 if the bone is invalid or an error occured (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):pos()

Returns Bs position (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):forward()

Returns a vector describing Bs forward direction (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):right()

Returns a vector describing Bs right direction (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):up()

Returns a vector describing Bs up direction (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):vel()

Returns Bs velocity (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):velL()

Returns Bs velocity in local coordinates (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):toWorld(![Vector](Type-Vector.png "Vector") Pos)

Transforms V from local coordinates (as seen from B) to world coordinates (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):toLocal(![Vector](Type-Vector.png "Vector") Pos)

Transforms V from world coordinates to local coordinates (as seen from B) (1 ops)

### ![Angle](Type-Angle.png "Angle") = ![Bone](Type-Bone.png "Bone"):angVel()

Returns Bs angular velocity (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):angVelVector()

Returns rotation axis, velocity and direction given as the vector's direction, magnitude and sense (1 ops)

### ![Angle](Type-Angle.png "Angle") = ![Bone](Type-Bone.png "Bone"):angles()

Returns Bs pitch, yaw and roll angles (1 ops)

### ![Number](Type-Number.png "Number") = ![Bone](Type-Bone.png "Bone"):bearing(![Vector](Type-Vector.png "Vector") Pos)

Gets the bearing from the bone to the vector (1 ops)

### ![Number](Type-Number.png "Number") = ![Bone](Type-Bone.png "Bone"):elevation(![Vector](Type-Vector.png "Vector") Pos)

Gets the elevation from the bone to the vector (1 ops)

### ![Angle](Type-Angle.png "Angle") = ![Bone](Type-Bone.png "Bone"):heading(![Vector](Type-Vector.png "Vector") Pos)

Gets the elevation and bearing from the bone to the vector (1 ops)

### ![Number](Type-Number.png "Number") = ![Bone](Type-Bone.png "Bone"):mass()

Returns Bs mass (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):massCenter()

Returns Bs Center of Mass (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):massCenterL()

Returns Bs Center of Mass in local coordinates (1 ops)

### ![Bone](Type-Bone.png "Bone"):setMass(![Number](Type-Number.png "Number") Mass)

Sets the mass of the bone (between 0.001 and 50,000) (1 ops)

### ![Vector](Type-Vector.png "Vector") = ![Bone](Type-Bone.png "Bone"):inertia()

Gets the principal components of Bs inertia tensor in the form vec(Ixx, Iyy, Izz) (1 ops)

### ![Bone](Type-Bone.png "Bone"):applyForce(![Vector](Type-Vector.png "Vector") Force)

Applies force to the bone according to the given vector's direction and magnitude (30 ops)

### ![Bone](Type-Bone.png "Bone"):applyOffsetForce(![Vector](Type-Vector.png "Vector") Force)

Applies force to the bone according to the first vector from the location of the second (30 ops)

### ![Bone](Type-Bone.png "Bone"):applyAngForce(![Angle](Type-Angle.png "Angle") Angforce)

Applies torque to the bone according to the given angle (30 ops)

### ![Bone](Type-Bone.png "Bone"):applyTorque(![Vector](Type-Vector.png "Vector") Torque)

Applies torque to the bone according to the given vector, representing the torque axis, magnitude and direction (30 ops)

### ![Number](Type-Number.png "Number") = ![Bone](Type-Bone.png "Bone"):isFrozen()

Returns 1 if B is frozen, 0 otherwise (2 ops)

### ![String](Type-String.png "String") = toString(![Bone](Type-Bone.png "Bone") B)

Converts bone to string (2 ops)