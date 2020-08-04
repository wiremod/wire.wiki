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

# Compat

### ![String](Type-String.png "String") = ![Number](Type-Number.png "Number"):teamName()

Returns the name of the team associated with the team number (10 ops)

### ![Number](Type-Number.png "Number") = ![Number](Type-Number.png "Number"):teamScore()

Returns the score of the team associated with the team number (10 ops)

### ![Number](Type-Number.png "Number") = ![Number](Type-Number.png "Number"):teamPlayers()

Returns the number of players of the team associated with the team number (10 ops)

### ![Number](Type-Number.png "Number") = ![Number](Type-Number.png "Number"):teamDeaths()

Returns the number of deaths of the team associated with the team number (10 ops)

### ![Number](Type-Number.png "Number") = ![Number](Type-Number.png "Number"):teamFrags()

Returns the number of kills of the team associated with the team number (10 ops)

### setColor(![Number](Type-Number.png "Number") R, ![Number](Type-Number.png "Number") G)

Sets the color of the E2 chip (10 ops)

### applyForce(![Vector](Type-Vector.png "Vector") Force)

Applies force to the E2 chip according to the given vector's direction and magnitude (30 ops)

### applyOffsetForce(![Vector](Type-Vector.png "Vector") Force)

Applies force to the E2 chip according to the first vector from the location of the second (30 ops)

### applyAngForce(![Angle](Type-Angle.png "Angle") Angforce)

Applies torque to the E2 chip according to the given angle (30 ops)

### applyTorque(![Vector](Type-Vector.png "Vector") Torque)

Applies torque to the E2 chip according to the given vector, representing the torque axis, magnitude and direction (30 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):height()

Gets the height of a player or npc (10 ops)