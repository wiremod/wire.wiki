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

# Custom/ftrace

### Ftrace = noFTrace()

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

### Ftrace = newFTrace()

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