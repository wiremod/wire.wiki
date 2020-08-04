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

# Custom/ftrace

### Ftrace = nil()

 (nil ops)

### Ftrace = nil()

 (1 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace(![Vector](Type-Vector.png "Vector") Vp, ![Vector](Type-Vector.png "Vector") Vd)

 (20 ops)

### Ftrace = newFTrace(![Vector](Type-Vector.png "Vector") Vp, ![Vector](Type-Vector.png "Vector") Vd)

 (20 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = newFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = newFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = newFTrace(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace(![Number](Type-Number.png "Number") Nl)

 (20 ops)

### Ftrace = newFTrace(![Number](Type-Number.png "Number") Nl)

 (20 ops)

### Ftrace = ![Entity](Type-Entity.png "Entity"):setFTrace()

 (20 ops)

### Ftrace = nil()

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee, ![Vector](Type-Vector.png "Vector") Vp, ![Vector](Type-Vector.png "Vector") Vd)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Vector](Type-Vector.png "Vector") Vp, ![Vector](Type-Vector.png "Vector") Vd)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee, ![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee, ![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Vector](Type-Vector.png "Vector") Vp)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Number](Type-Number.png "Number") Nl)

 (20 ops)

### Ftrace = Ftrace:getCopy(![Entity](Type-Entity.png "Entity") Ee)

 (20 ops)

### Ftrace = Ftrace:getCopy()

 (20 ops)

### Ftrace = Ftrace:addEntHitSkip(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### Ftrace = Ftrace:remEntHitSkip(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### Ftrace = Ftrace:remEntHitSkip()

 (3 ops)

### Ftrace = Ftrace:addEntHitOnly(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### Ftrace = Ftrace:remEntHitOnly(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### Ftrace = Ftrace:remEntHitOnly()

 (3 ops)

### Ftrace = Ftrace:remEntHit()

 (3 ops)

### Ftrace = Ftrace:remHit()

 (3 ops)

### Ftrace = Ftrace:remHit(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:addHitSkip(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:remHitSkip(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:addHitOnly(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:remHitOnly(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:addHitSkip(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:remHitSkip(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:addHitOnly(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:remHitOnly(![String](Type-String.png "String") Sm)

 (3 ops)

### Ftrace = Ftrace:rayMove()

 (3 ops)

### Ftrace = Ftrace:rayMove(![Number](Type-Number.png "Number") Nl)

 (3 ops)

### Ftrace = Ftrace:rayMove(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayMove(![Number](Type-Number.png "Number") Nx, ![Number](Type-Number.png "Number") Ny)

 (3 ops)

### Ftrace = Ftrace:rayMove(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayAmend(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayAmend(![Number](Type-Number.png "Number") Nx, ![Number](Type-Number.png "Number") Ny)

 (3 ops)

### Ftrace = Ftrace:rayAmend(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayMul(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### Ftrace = Ftrace:rayMul(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayMul(![Number](Type-Number.png "Number") Nx, ![Number](Type-Number.png "Number") Ny)

 (3 ops)

### Ftrace = Ftrace:rayDiv(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### Ftrace = Ftrace:rayDiv(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayDiv(![Number](Type-Number.png "Number") Nx, ![Number](Type-Number.png "Number") Ny)

 (3 ops)

### Ftrace = Ftrace:rayAim(![Vector](Type-Vector.png "Vector") Vv)

 (3 ops)

### Ftrace = Ftrace:rayAim(![Number](Type-Number.png "Number") Nx, ![Number](Type-Number.png "Number") Ny)

 (3 ops)

### ![Entity](Type-Entity.png "Entity") = Ftrace:getChip()

 (3 ops)

### ![Entity](Type-Entity.png "Entity") = Ftrace:getBase()

 (3 ops)

### Ftrace = Ftrace:setBase(![Entity](Type-Entity.png "Entity") Ee)

 (3 ops)

### Ftrace = Ftrace:remBase()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isIgnoreWorld()

 (3 ops)

### Ftrace = Ftrace:setIsIgnoreWorld(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPos()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosLocal()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosWorld()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosLocal(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosWorld(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosLocal(![Vector](Type-Vector.png "Vector") Vp)

 (7 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getPosWorld(![Vector](Type-Vector.png "Vector") Vp)

 (7 ops)

### Ftrace = Ftrace:setPos(![Vector](Type-Vector.png "Vector") Vo)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDir()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirLocal()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirWorld()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirLocal(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirWorld(![Entity](Type-Entity.png "Entity") Ve)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirLocal(![Angle](Type-Angle.png "Angle") Va)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getDirWorld(![Angle](Type-Angle.png "Angle") Va)

 (3 ops)

### Ftrace = Ftrace:setDir(![Vector](Type-Vector.png "Vector") Vd)

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getLen()

 (3 ops)

### Ftrace = Ftrace:setLen(![Number](Type-Number.png "Number") Nl)

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getMask()

 (3 ops)

### Ftrace = Ftrace:setMask(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getCollideGroup()

 (3 ops)

### Ftrace = Ftrace:setCollideGroup(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getStart()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getStop()

 (3 ops)

### Ftrace = Ftrace:smpLocal()

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Angle](Type-Angle.png "Angle") Va)

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Vector](Type-Vector.png "Vector") Vp)

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Vector](Type-Vector.png "Vector") Vp)

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### Ftrace = Ftrace:smpLocal(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### Ftrace = Ftrace:smpWorld()

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Angle](Type-Angle.png "Angle") Va)

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Vector](Type-Vector.png "Vector") Vp)

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Vector](Type-Vector.png "Vector") Vp)

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### Ftrace = Ftrace:smpWorld(![Entity](Type-Entity.png "Entity") Ve)

 (12 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isHitNoDraw()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isHitNonWorld()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isHit()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isHitSky()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isHitWorld()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getHitBox()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getMatType()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getHitGroup()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getHitPos()

 (8 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getHitNormal()

 (8 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getNormal()

 (8 ops)

### ![String](Type-String.png "String") = Ftrace:getHitTexture()

 (8 ops)

### ![Vector](Type-Vector.png "Vector") = Ftrace:getStartPos()

 (8 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getSurfPropsID()

 (3 ops)

### ![String](Type-String.png "String") = Ftrace:getSurfPropsName()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getBone()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getFraction()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getFractionLen()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isStartSolid()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:isAllSolid()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getFractionLS()

 (3 ops)

### ![Number](Type-Number.png "Number") = Ftrace:getFractionLenLS()

 (3 ops)

### ![Entity](Type-Entity.png "Entity") = Ftrace:getEntity()

 (3 ops)

### Ftrace = Ftrace:dumpItem(![Number](Type-Number.png "Number") Nn)

 (15 ops)

### Ftrace = Ftrace:dumpItem(![String](Type-String.png "String") Sn)

 (15 ops)

### Ftrace = Ftrace:dumpItem(![String](Type-String.png "String") Nt)

 (15 ops)

### Ftrace = Ftrace:dumpItem(![String](Type-String.png "String") Nt)

 (15 ops)