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

# Custom/stcontrol

### Stcontrol = noStControl()

 (1 ops)

### Stcontrol = newStControl()

 (20 ops)

### Stcontrol = newStControl(![Number](Type-Number.png "Number") Nto)

 (20 ops)

### Stcontrol = Stcontrol:getCopy()

 (20 ops)

### Stcontrol = Stcontrol:getCopy(![Number](Type-Number.png "Number") Nt)

 (20 ops)

### Stcontrol = Stcontrol:setGainP(![Number](Type-Number.png "Number") Np)

 (7 ops)

### Stcontrol = Stcontrol:setGainI(![Number](Type-Number.png "Number") Ni)

 (7 ops)

### Stcontrol = Stcontrol:setGainD(![Number](Type-Number.png "Number") Nd)

 (7 ops)

### Stcontrol = Stcontrol:setGainPI(![Number](Type-Number.png "Number") Np)

 (7 ops)

### Stcontrol = Stcontrol:setGainPI(![Vector2](Type-Vector2.png "Vector2") Vv)

 (7 ops)

### Stcontrol = Stcontrol:setGainPI(![Array](Type-Array.png "Array") Aa)

 (7 ops)

### Stcontrol = Stcontrol:setGainPD(![Number](Type-Number.png "Number") Np)

 (7 ops)

### Stcontrol = Stcontrol:setGainPD(![Vector2](Type-Vector2.png "Vector2") Vv)

 (7 ops)

### Stcontrol = Stcontrol:setGainPD(![Array](Type-Array.png "Array") Aa)

 (7 ops)

### Stcontrol = Stcontrol:setGainID(![Number](Type-Number.png "Number") Ni)

 (7 ops)

### Stcontrol = Stcontrol:setGainID(![Vector2](Type-Vector2.png "Vector2") Vv)

 (7 ops)

### Stcontrol = Stcontrol:setGainID(![Array](Type-Array.png "Array") Aa)

 (7 ops)

### Stcontrol = Stcontrol:setGain(![Number](Type-Number.png "Number") Np, ![Number](Type-Number.png "Number") Ni)

 (7 ops)

### Stcontrol = Stcontrol:setGain(![Array](Type-Array.png "Array") Aa)

 (7 ops)

### Stcontrol = Stcontrol:setGain(![Vector](Type-Vector.png "Vector") Vv)

 (7 ops)

### Stcontrol = Stcontrol:remGainP()

 (7 ops)

### Stcontrol = Stcontrol:remGainI()

 (7 ops)

### Stcontrol = Stcontrol:remGainD()

 (7 ops)

### Stcontrol = Stcontrol:remGainPI()

 (7 ops)

### Stcontrol = Stcontrol:remGainPD()

 (7 ops)

### Stcontrol = Stcontrol:remGainID()

 (7 ops)

### Stcontrol = Stcontrol:remGain()

 (7 ops)

### ![Vector](Type-Vector.png "Vector") = Stcontrol:getGain()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getGainPI()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getGainPD()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getGainID()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getGainP()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getGainI()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getGainD()

 (3 ops)

### Stcontrol = Stcontrol:setBias(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getBias()

 (3 ops)

### ![String](Type-String.png "String") = Stcontrol:getType()

 (3 ops)

### Stcontrol = Stcontrol:setWindup(![Number](Type-Number.png "Number") Nd)

 (3 ops)

### Stcontrol = Stcontrol:setWindup(![Array](Type-Array.png "Array") Aa)

 (3 ops)

### Stcontrol = Stcontrol:setWindup(![Vector2](Type-Vector2.png "Vector2") Vv)

 (3 ops)

### Stcontrol = Stcontrol:setWindupD(![Number](Type-Number.png "Number") Nd)

 (3 ops)

### Stcontrol = Stcontrol:setWindupU(![Number](Type-Number.png "Number") Nu)

 (3 ops)

### Stcontrol = Stcontrol:remWindup()

 (3 ops)

### Stcontrol = Stcontrol:remWindupD()

 (3 ops)

### Stcontrol = Stcontrol:remWindupU()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getWindup()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getWindupD()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getWindupU()

 (3 ops)

### Stcontrol = Stcontrol:setPowerP(![Number](Type-Number.png "Number") Np)

 (8 ops)

### Stcontrol = Stcontrol:setPowerI(![Number](Type-Number.png "Number") Ni)

 (8 ops)

### Stcontrol = Stcontrol:setPowerD(![Number](Type-Number.png "Number") Nd)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPI(![Number](Type-Number.png "Number") Np)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPI(![Vector2](Type-Vector2.png "Vector2") Vv)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPI(![Array](Type-Array.png "Array") Aa)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPD(![Number](Type-Number.png "Number") Np)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPD(![Vector2](Type-Vector2.png "Vector2") Vv)

 (8 ops)

### Stcontrol = Stcontrol:setPowerPD(![Array](Type-Array.png "Array") Aa)

 (8 ops)

### Stcontrol = Stcontrol:setPowerID(![Number](Type-Number.png "Number") Ni)

 (8 ops)

### Stcontrol = Stcontrol:setPowerID(![Vector2](Type-Vector2.png "Vector2") Vv)

 (8 ops)

### Stcontrol = Stcontrol:setPowerID(![Array](Type-Array.png "Array") Aa)

 (8 ops)

### Stcontrol = Stcontrol:setPower(![Number](Type-Number.png "Number") Np, ![Number](Type-Number.png "Number") Ni)

 (8 ops)

### Stcontrol = Stcontrol:setPower(![Array](Type-Array.png "Array") Aa)

 (8 ops)

### Stcontrol = Stcontrol:setPower(![Vector](Type-Vector.png "Vector") Vv)

 (8 ops)

### ![Vector](Type-Vector.png "Vector") = Stcontrol:getPower()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getPowerP()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getPowerI()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getPowerD()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getPowerPI()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getPowerPD()

 (3 ops)

### ![Vector2](Type-Vector2.png "Vector2") = Stcontrol:getPowerID()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getErrorNow()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getErrorOld()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getErrorDelta()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeNow()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeOld()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeDelta()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeSample()

 (3 ops)

### Stcontrol = Stcontrol:setTimeSample(![Number](Type-Number.png "Number") Nt)

 (3 ops)

### Stcontrol = Stcontrol:remTimeSample()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeBench()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getTimeRatio()

 (3 ops)

### Stcontrol = Stcontrol:setIsIntegral(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isIntegral()

 (3 ops)

### Stcontrol = Stcontrol:setIsDerivative(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isDerivative()

 (3 ops)

### Stcontrol = Stcontrol:setIsCombined(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isCombined()

 (3 ops)

### Stcontrol = Stcontrol:setIsManual(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isManual()

 (3 ops)

### Stcontrol = Stcontrol:setManual(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getManual()

 (3 ops)

### Stcontrol = Stcontrol:setIsInverted(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isInverted()

 (3 ops)

### Stcontrol = Stcontrol:setIsActive(![Number](Type-Number.png "Number") Nn)

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:isActive()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getControl()

 (3 ops)

### ![Vector](Type-Vector.png "Vector") = Stcontrol:getControlTerm()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getControlTermP()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getControlTermI()

 (3 ops)

### ![Number](Type-Number.png "Number") = Stcontrol:getControlTermD()

 (3 ops)

### Stcontrol = Stcontrol:resState()

 (3 ops)

### Stcontrol = Stcontrol:setState(![Number](Type-Number.png "Number") Nr)

 (20 ops)

### Stcontrol = Stcontrol:tuneAutoZN(![Number](Type-Number.png "Number") Uk)

 (7 ops)

### Stcontrol = Stcontrol:tuneAutoZN(![Number](Type-Number.png "Number") Uk, ![Number](Type-Number.png "Number") Ut)

 (7 ops)

### Stcontrol = Stcontrol:tuneProcZN(![Number](Type-Number.png "Number") Uk, ![Number](Type-Number.png "Number") Ut)

 (7 ops)

### Stcontrol = Stcontrol:tuneProcCC(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneProcCHRSP(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneOverCHRSP(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneProcCHRLR(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneOverCHRLR(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneAH(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneISE(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneIAE(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:tuneITAE(![Number](Type-Number.png "Number") Nk, ![Number](Type-Number.png "Number") Nt)

 (7 ops)

### Stcontrol = Stcontrol:dumpItem(![Number](Type-Number.png "Number") Nn)

 (15 ops)

### Stcontrol = Stcontrol:dumpItem(![String](Type-String.png "String") Sn)

 (15 ops)

### Stcontrol = Stcontrol:dumpItem(![String](Type-String.png "String") Nt)

 (15 ops)

### Stcontrol = Stcontrol:dumpItem(![String](Type-String.png "String") Nt)

 (15 ops)