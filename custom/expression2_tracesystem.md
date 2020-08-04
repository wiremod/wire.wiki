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

# Custom/tracesystem

### Tracedata = nil()

 (nil ops)

### ![Number](Type-Number.png "Number") = nil()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayPlaneIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayFaceIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos, ![Vector](Type-Vector.png "Vector") Normal, ![Vector](Type-Vector.png "Vector") Size)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayPolygonIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Vertex1, ![Vector](Type-Vector.png "Vector") Vertex2)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayAABBoxIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayOBBoxIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos, ![Vector](Type-Vector.png "Vector") Size)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayCircleIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos, ![Vector](Type-Vector.png "Vector") Normal)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = raySphereIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayAAEllipsoidIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = rayOEllipsoidIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos, ![Vector](Type-Vector.png "Vector") Size)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = coneSphereIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir, ![Vector](Type-Vector.png "Vector") Pos, ![Number](Type-Number.png "Number") Radius)

 (nil ops)

### ![Number](Type-Number.png "Number") = nil()

 (nil ops)

### tsShapeShare(![Number](Type-Number.png "Number") Share)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeCreate(![Number](Type-Number.png "Number") Index, ![String](Type-String.png "String") Model, ![Number](Type-Number.png "Number") Radius, ![Number](Type-Number.png "Number") Rotation, ![Vector](Type-Vector.png "Vector") Pos, ![Vector](Type-Vector.png "Vector") Normal, ![Vector](Type-Vector.png "Vector") Size, ![Angle](Type-Angle.png "Angle") Ang, ![Vector](Type-Vector.png "Vector") Vertex1, ![Vector](Type-Vector.png "Vector") Vertex2)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeCreate(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapePolygon(![Number](Type-Number.png "Number") Index, ![Vector](Type-Vector.png "Vector") Vertex1, ![Vector](Type-Vector.png "Vector") Vertex2)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeModel(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeRadius(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeRotation(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapePos(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeVertices(![Number](Type-Number.png "Number") Index, ![Vector](Type-Vector.png "Vector") Vertex1, ![Vector](Type-Vector.png "Vector") Vertex2)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeAng(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeNormal(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeSize(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeParent(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = tsShapeRemove(![Number](Type-Number.png "Number") Index)

 (nil ops)

### nil()

 (nil ops)

### Tracedata = tsRayPlaneIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayFaceIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayPolygonIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayBoxIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayCircleIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRaySphereIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayEllipsoidIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsRayIntersection(![Vector](Type-Vector.png "Vector") Start)

 (nil ops)

### Tracedata = tsConeSphereIntersection(![Vector](Type-Vector.png "Vector") Start, ![Vector](Type-Vector.png "Vector") Dir)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:sortByDistance(![Vector](Type-Vector.png "Vector") Pos)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:count()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:hit()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:hit(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:hitAngle()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:hitAngle(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:index()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:index(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:distance()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:distance(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:radius()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:radius(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:rotation()

 (nil ops)

### ![Number](Type-Number.png "Number") = Tracedata:rotation(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![String](Type-String.png "String") = Tracedata:model()

 (nil ops)

### ![String](Type-String.png "String") = Tracedata:model(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:hitPos()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:hitPos(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:pos()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:pos(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:vertices()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:vertices(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Angle](Type-Angle.png "Angle") = Tracedata:ang()

 (nil ops)

### ![Angle](Type-Angle.png "Angle") = Tracedata:ang(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:hitNormal()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:hitNormal(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:size()

 (nil ops)

### ![Vector](Type-Vector.png "Vector") = Tracedata:size(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:parent()

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:parent(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:entity()

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:entity(![Number](Type-Number.png "Number") Index)

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:owner()

 (nil ops)

### ![Entity](Type-Entity.png "Entity") = Tracedata:owner(![Number](Type-Number.png "Number") Index)

 (nil ops)