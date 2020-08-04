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

# Constraint

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):getConstraints()

Returns an array with all entities directly or indirectly constrained to E, except E itself. Deprecated, use E:getConnectedEntities(...) instead. (20 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):getConnectedEntities(... This)

Returns an array with all entities directly or indirectly constrained or parented to E, including E itself. (20 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):getConnectedEntities(![Array](Type-Array.png "Array") Filters)

Returns an array with all entities directly or indirectly constrained or parented to E, including E itself. (20 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):hasConstraints()

Returns the number of the constraints E has (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):hasConstraints(![String](Type-String.png "String") Constrainttype)

Returns the number of the constraints E has with the given constraint type (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isConstrained()

Returns 1 if E has constraints, 0 if not (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isWeldedTo()

Returns the first entity E was welded to (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isWeldedTo(![Number](Type-Number.png "Number") Index)

Returns the Nth entity E was welded to (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isConstrainedTo()

Returns the first entity E was constrained to (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isConstrainedTo(![Number](Type-Number.png "Number") Index)

Returns the Nth entity E was constrained to (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isConstrainedTo(![String](Type-String.png "String") Constrainttype)

Returns the first entity E was constrained to with the given constraint type (see the types list below) (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):isConstrainedTo(![String](Type-String.png "String") Constrainttype)

Returns the Nth entity E was constrained to with the given constraint type (see the types list below) (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):parent()

Returns the entity E is parented to (5 ops)

### ![Bone](Type-Bone.png "Bone") = ![Entity](Type-Entity.png "Entity"):parentBone()

Returns the bone E is parented to (5 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):children()

Returns an array containing all the children of the entity - that is, every entity whose parent is this entity (20 ops)