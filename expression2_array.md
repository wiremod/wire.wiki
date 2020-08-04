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

# Array

### ![Array](Type-Array.png "Array") = array(...)

Creates an array (1 ops)

### ![Array](Type-Array.png "Array") = nil()

 (1 ops)

### ![Array](Type-Array.png "Array") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Bone](Type-Bone.png "Bone") = nil()

 (5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (5 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = nil()

 (5 ops)

### ![Vector](Type-Vector.png "Vector") = nil()

 (5 ops)

### ![String](Type-String.png "String") = nil()

 (5 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = nil()

 (5 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = nil()

 (5 ops)

### ![Angle](Type-Angle.png "Angle") = nil()

 (5 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = nil()

 (5 ops)

### ![Vector4](Type-Vector4.png "Vector4") = nil()

 (5 ops)

### Tracedata = nil()

 (5 ops)

### ![Vector2](Type-Vector2.png "Vector2") = nil()

 (5 ops)

### ![RangerData](Type-RangerData.png "RangerData") = nil()

 (5 ops)

### ![Matrix](Type-Matrix.png "Matrix") = nil()

 (5 ops)

### Ftrace = nil()

 (5 ops)

### Effect = nil()

 (5 ops)

### ![WireLink](Type-WireLink.png "WireLink") = nil()

 (5 ops)

### Stcontrol = nil()

 (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

 (5 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):complex(![Number](Type-Number.png "Number"))

Returns the complex stored in the array under specified index. Deprecated, use R[N,complex] instead (5 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):number(![Number](Type-Number.png "Number"))

Returns the number stored in the array under specified index. Deprecated, use R[N,number] instead (5 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):vector2(![Number](Type-Number.png "Number"))

Returns the vector2 stored in the array under specified index. Deprecated, use R[N,vector2] instead (5 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):matrix4(![Number](Type-Number.png "Number"))

Returns the matrix4 stored in the array under specified index. Deprecated, use R[N,matrix4] instead (5 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):vector(![Number](Type-Number.png "Number"))

Returns the vector stored in the array under specified index. Deprecated, use R[N,vector] instead (5 ops)

### Effect = ![Array](Type-Array.png "Array"):effect(![Number](Type-Number.png "Number"))

Returns the effect stored in the array under specified index. Deprecated, use R[N,effect] instead (5 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):matrix2(![Number](Type-Number.png "Number"))

Returns the matrix2 stored in the array under specified index. Deprecated, use R[N,matrix2] instead (5 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):angle(![Number](Type-Number.png "Number"))

Returns the angle stored in the array under specified index. Deprecated, use R[N,angle] instead (5 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):vector4(![Number](Type-Number.png "Number"))

Returns the vector4 stored in the array under specified index. Deprecated, use R[N,vector4] instead (5 ops)

### Ftrace = ![Array](Type-Array.png "Array"):ftrace(![Number](Type-Number.png "Number"))

Returns the ftrace stored in the array under specified index. Deprecated, use R[N,ftrace] instead (5 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):ranger(![Number](Type-Number.png "Number"))

Returns the ranger stored in the array under specified index. Deprecated, use R[N,ranger] instead (5 ops)

### Tracedata = ![Array](Type-Array.png "Array"):tracedata(![Number](Type-Number.png "Number"))

Returns the tracedata stored in the array under specified index. Deprecated, use R[N,tracedata] instead (5 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):string(![Number](Type-Number.png "Number"))

Returns the string stored in the array under specified index. Deprecated, use R[N,string] instead (5 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):wirelink(![Number](Type-Number.png "Number"))

Returns the wirelink stored in the array under specified index. Deprecated, use R[N,wirelink] instead (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):entity(![Number](Type-Number.png "Number"))

Returns the entity stored in the array under specified index. Deprecated, use R[N,entity] instead (5 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):bone(![Number](Type-Number.png "Number"))

Returns the bone stored in the array under specified index. Deprecated, use R[N,bone] instead (5 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):matrix(![Number](Type-Number.png "Number"))

Returns the matrix stored in the array under specified index. Deprecated, use R[N,matrix] instead (5 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):quaternion(![Number](Type-Number.png "Number"))

Returns the quaternion stored in the array under specified index. Deprecated, use R[N,quaternion] instead (5 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):stcontrol(![Number](Type-Number.png "Number"))

Returns the stcontrol stored in the array under specified index. Deprecated, use R[N,stcontrol] instead (5 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = nil()

 (5 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = nil()

 (5 ops)

### ![Vector4](Type-Vector4.png "Vector4") = nil()

 (5 ops)

### ![Matrix](Type-Matrix.png "Matrix") = nil()

 (5 ops)

### ![WireLink](Type-WireLink.png "WireLink") = nil()

 (5 ops)

### ![Vector2](Type-Vector2.png "Vector2") = nil()

 (5 ops)

### ![RangerData](Type-RangerData.png "RangerData") = nil()

 (5 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = nil()

 (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

 (5 ops)

### Ftrace = nil()

 (5 ops)

### Stcontrol = nil()

 (5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (5 ops)

### Effect = nil()

 (5 ops)

### ![Vector](Type-Vector.png "Vector") = nil()

 (5 ops)

### ![Bone](Type-Bone.png "Bone") = nil()

 (5 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = nil()

 (5 ops)

### Tracedata = nil()

 (5 ops)

### ![Angle](Type-Angle.png "Angle") = nil()

 (5 ops)

### ![String](Type-String.png "String") = nil()

 (5 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):setVector(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,vector] = X instead (5 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):setQuaternion(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,quaternion] = X instead (5 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):setNumber(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,number] = X instead (5 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):setAngle(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,angle] = X instead (5 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):setWirelink(![Number](Type-Number.png "Number"), ![WireLink](Type-WireLink.png "WireLink"))

Sets a variable at specified index. Deprecated, use R[N,wirelink] = X instead (5 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):setMatrix(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,matrix] = X instead (5 ops)

### Effect = ![Array](Type-Array.png "Array"):setEffect(![Number](Type-Number.png "Number"), Effect)

Sets a variable at specified index. Deprecated, use R[N,effect] = X instead (5 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):setRanger(![Number](Type-Number.png "Number"), ![RangerData](Type-RangerData.png "RangerData"))

Sets a variable at specified index. Deprecated, use R[N,ranger] = X instead (5 ops)

### Tracedata = ![Array](Type-Array.png "Array"):setTracedata(![Number](Type-Number.png "Number"), Tracedata)

Sets a variable at specified index. Deprecated, use R[N,tracedata] = X instead (5 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):setStcontrol(![Number](Type-Number.png "Number"), Stcontrol)

Sets a variable at specified index. Deprecated, use R[N,stcontrol] = X instead (5 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):setString(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,string] = X instead (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):setEntity(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,entity] = X instead (5 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):setComplex(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,complex] = X instead (5 ops)

### Ftrace = ![Array](Type-Array.png "Array"):setFtrace(![Number](Type-Number.png "Number"), Ftrace)

Sets a variable at specified index. Deprecated, use R[N,ftrace] = X instead (5 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):setMatrix2(![Number](Type-Number.png "Number"), ![Matrix4](Type-Matrix2.png "Matrix2"))

Sets a variable at specified index. Deprecated, use R[N,matrix2] = X instead (5 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):setVector2(![Number](Type-Number.png "Number"), ![Vector2](Type-Vector2.png "Vector2"))

Sets a variable at specified index. Deprecated, use R[N,vector2] = X instead (5 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):setVector4(![Number](Type-Number.png "Number"), ![Vector4](Type-Vector4.png "Vector4"))

Sets a variable at specified index. Deprecated, use R[N,vector4] = X instead (5 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):setMatrix4(![Number](Type-Number.png "Number"), ![Matrix4](Type-Matrix4.png "Matrix4"))

Sets a variable at specified index. Deprecated, use R[N,matrix4] = X instead (5 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):setBone(![Number](Type-Number.png "Number"))

Sets a variable at specified index. Deprecated, use R[N,bone] = X instead (5 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):pushStcontrol(Stcontrol)

Saves the data at the end of the array (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):pushWirelink(![WireLink](Type-WireLink.png "WireLink"))

Saves the data at the end of the array (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):pushAngle(![Angle](Type-Angle.png "Angle"))

Saves the data at the end of the array (7 ops)

### Effect = ![Array](Type-Array.png "Array"):pushEffect(Effect)

Saves the data at the end of the array (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):pushFtrace(Ftrace)

Saves the data at the end of the array (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):pushEntity(![Entity](Type-Entity.png "Entity"))

Saves the data at the end of the array (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):pushTracedata(Tracedata)

Saves the data at the end of the array (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):pushMatrix4(![Matrix4](Type-Matrix4.png "Matrix4"))

Saves the data at the end of the array (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):pushQuaternion(![Quaternion](Type-Quaternion.png "Quaternion"))

Saves the data at the end of the array (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):pushVector(![Vector](Type-Vector.png "Vector"))

Saves the data at the end of the array (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):pushBone(![Bone](Type-Bone.png "Bone"))

Saves the data at the end of the array (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):pushRanger(![RangerData](Type-RangerData.png "RangerData"))

Saves the data at the end of the array (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):pushMatrix2(![Matrix4](Type-Matrix2.png "Matrix2"))

Saves the data at the end of the array (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):pushComplex(![ComplexNumber](Type-ComplexNumber.png "ComplexNumber"))

Saves the data at the end of the array (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):pushNumber(![Number](Type-Number.png "Number"))

Saves the data at the end of the array (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):pushMatrix(![Matrix](Type-Matrix.png "Matrix"))

Saves the data at the end of the array (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):pushString(![String](Type-String.png "String"))

Saves the data at the end of the array (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):pushVector4(![Vector4](Type-Vector4.png "Vector4"))

Saves the data at the end of the array (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):pushVector2(![Vector2](Type-Vector2.png "Vector2"))

Saves the data at the end of the array (7 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):insertStcontrol(![Number](Type-Number.png "Number"), Stcontrol)

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):insertBone(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### Effect = ![Array](Type-Array.png "Array"):insertEffect(![Number](Type-Number.png "Number"), Effect)

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):insertVector4(![Number](Type-Number.png "Number"), ![Vector4](Type-Vector4.png "Vector4"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):insertWirelink(![Number](Type-Number.png "Number"), ![WireLink](Type-WireLink.png "WireLink"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):insertFtrace(![Number](Type-Number.png "Number"), Ftrace)

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):insertNumber(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):insertMatrix4(![Number](Type-Number.png "Number"), ![Matrix4](Type-Matrix4.png "Matrix4"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):insertQuaternion(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):insertEntity(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):insertVector(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):insertMatrix2(![Number](Type-Number.png "Number"), ![Matrix4](Type-Matrix2.png "Matrix2"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):insertString(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):insertAngle(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):insertComplex(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):insertVector2(![Number](Type-Number.png "Number"), ![Vector2](Type-Vector2.png "Vector2"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):insertMatrix(![Number](Type-Number.png "Number"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):insertTracedata(![Number](Type-Number.png "Number"), Tracedata)

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):insertRanger(![Number](Type-Number.png "Number"), ![RangerData](Type-RangerData.png "RangerData"))

Inserts the variable at the specified position. Moves all other indexes up one step to compensate (7 ops)

### Effect = ![Array](Type-Array.png "Array"):popEffect()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):popVector()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):popVector4()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):popFtrace()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):popRanger()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):popQuaternion()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):popAngle()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):popWirelink()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):popMatrix4()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):popMatrix2()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):popBone()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):popString()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):popStcontrol()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):popNumber()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):popVector2()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):popComplex()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):popTracedata()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):popMatrix()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):popEntity()

Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):unshiftWirelink(![WireLink](Type-WireLink.png "WireLink"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):unshiftTracedata(Tracedata)

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):unshiftRanger(![RangerData](Type-RangerData.png "RangerData"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):unshiftString(![String](Type-String.png "String"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):unshiftVector4(![Vector4](Type-Vector4.png "Vector4"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):unshiftFtrace(Ftrace)

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):unshiftEntity(![Entity](Type-Entity.png "Entity"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):unshiftMatrix(![Matrix](Type-Matrix.png "Matrix"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):unshiftMatrix4(![Matrix4](Type-Matrix4.png "Matrix4"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):unshiftVector2(![Vector2](Type-Vector2.png "Vector2"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### Effect = ![Array](Type-Array.png "Array"):unshiftEffect(Effect)

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):unshiftNumber(![Number](Type-Number.png "Number"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):unshiftMatrix2(![Matrix4](Type-Matrix2.png "Matrix2"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):unshiftVector(![Vector](Type-Vector.png "Vector"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):unshiftQuaternion(![Quaternion](Type-Quaternion.png "Quaternion"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):unshiftStcontrol(Stcontrol)

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):unshiftComplex(![ComplexNumber](Type-ComplexNumber.png "ComplexNumber"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):unshiftBone(![Bone](Type-Bone.png "Bone"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):unshiftAngle(![Angle](Type-Angle.png "Angle"))

Adds the data to the beginning of the array. Will move all other entries up one address (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):shiftComplex()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### Effect = ![Array](Type-Array.png "Array"):shiftEffect()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):shiftAngle()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):shiftString()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):shiftVector2()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):shiftRanger()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):shiftEntity()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):shiftMatrix2()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):shiftMatrix()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):shiftStcontrol()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):shiftTracedata()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):shiftQuaternion()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):shiftBone()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):shiftFtrace()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):shiftVector()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):shiftMatrix4()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):shiftNumber()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):shiftVector4()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):shiftWirelink()

Deletes and returns the first element of the array, moving other entries down one address to compensate (7 ops)

### ![Quaternion](Type-Quaternion.png "Quaternion") = ![Array](Type-Array.png "Array"):removeQuaternion(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![ComplexNumber](Type-ComplexNumber.png "ComplexNumber") = ![Array](Type-Array.png "Array"):removeComplex(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### Ftrace = ![Array](Type-Array.png "Array"):removeFtrace(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### Tracedata = ![Array](Type-Array.png "Array"):removeTracedata(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Matrix4](Type-Matrix4.png "Matrix4") = ![Array](Type-Array.png "Array"):removeMatrix4(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Entity](Type-Entity.png "Entity") = ![Array](Type-Array.png "Array"):removeEntity(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### Effect = ![Array](Type-Array.png "Array"):removeEffect(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):removeString(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Matrix](Type-Matrix.png "Matrix") = ![Array](Type-Array.png "Array"):removeMatrix(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Bone](Type-Bone.png "Bone") = ![Array](Type-Array.png "Array"):removeBone(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Vector4](Type-Vector4.png "Vector4") = ![Array](Type-Array.png "Array"):removeVector4(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Vector](Type-Vector.png "Vector") = ![Array](Type-Array.png "Array"):removeVector(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![RangerData](Type-RangerData.png "RangerData") = ![Array](Type-Array.png "Array"):removeRanger(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![WireLink](Type-WireLink.png "WireLink") = ![Array](Type-Array.png "Array"):removeWirelink(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Vector2](Type-Vector2.png "Vector2") = ![Array](Type-Array.png "Array"):removeVector2(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### Stcontrol = ![Array](Type-Array.png "Array"):removeStcontrol(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Matrix4](Type-Matrix2.png "Matrix2") = ![Array](Type-Array.png "Array"):removeMatrix2(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Angle](Type-Angle.png "Angle") = ![Array](Type-Array.png "Array"):removeAngle(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):removeNumber(![Number](Type-Number.png "Number"))

Deletes and returns the specified entry, moving subsequent entries down to compensate (7 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### nil()

 (0 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):pop()

Removes the last entry in the array and returns 1 if removed (2 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):shift()

Removes the first element of the array; all other entries will move down one address and returns 1 if removed (3 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):remove(![Number](Type-Number.png "Number") Index)

Removes the specified entry, moving subsequent entries down to compensate and returns 1 if removed (2 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):unset(![Number](Type-Number.png "Number") Index)

Force removes the specified entry, without moving subsequent entries down and returns 1 if removed (2 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):exists(![Number](Type-Number.png "Number") Index)

Returns 1 if the array contains any value at specified index (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):count()

Returns the number of entries in the array (3 ops)

### ![Array](Type-Array.png "Array"):clear()

Clears the array (1 ops)

### ![Array](Type-Array.png "Array") = ![Array](Type-Array.png "Array"):clone()

Returns a copy of the array (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):sum()

Adds all numbers in the array together and returns result (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):average()

Gives the average of all numbers in array (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):min()

Returns the smallest number in array (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):minIndex()

Returns the index of the smallest number in array (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):max()

Returns the largest number in array (1 ops)

### ![Number](Type-Number.png "Number") = ![Array](Type-Array.png "Array"):maxIndex()

Returns the index of the largest number in array (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat()

Concatenates all values in the array (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat(![String](Type-String.png "String") Delimiter)

Concatenates all values in the array with the specified string in between each (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat(![String](Type-String.png "String") Delimiter)

Concatenates all values in the array, starting at index N, with string S in between each (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat(![String](Type-String.png "String") Delimiter, ![Number](Type-Number.png "Number") Startindex)

Concatenates all values in the array, starting at index N1 and ending at N2, with string S in between each (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat(![Number](Type-Number.png "Number") Startindex)

Concatenates all values in the array, starting at index N (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):concat(![Number](Type-Number.png "Number") Startindex)

Concatenates all values in the array, starting at index N1 and ending at N2 (1 ops)

### ![String](Type-String.png "String") = ![Array](Type-Array.png "Array"):id()

Returns the unique ID of the array (1 ops)

### ![Array](Type-Array.png "Array") = ![Array](Type-Array.png "Array"):add(![Array](Type-Array.png "Array") Other)

Adds the contents of the second array to the end of the first array. Returns new array (1 ops)

### ![Array](Type-Array.png "Array") = ![Array](Type-Array.png "Array"):merge(![Array](Type-Array.png "Array") Other)

Merges R2 with R. Any variables with the same indexes are overwritten by R2's variables (1 ops)