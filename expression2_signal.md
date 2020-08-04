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

# Signal

### signalSetGroup(![String](Type-String.png "String") Group)

Sets the E-2's current signal group to S, this is applied during runOnSignal, signalSend, and signalSetOnRemove calls, so call it first (5 ops)

### ![String](Type-String.png "String") = nil()

Gets the E-2's current signal group (5 ops)

### runOnSignal(![String](Type-String.png "String") Name, ![Number](Type-Number.png "Number") Scope)

If N2 == 0 the chip will no longer run on this signal, otherwise it makes this chip execute when signal S is sent by someone in scope N (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the chip was executed because of any signal, regardless of name, group or scope. Returns 0 otherwise (1 ops)

### ![Number](Type-Number.png "Number") = signalClk(![String](Type-String.png "String") Name)

Returns 1 if the chip was executed because the signal S was sent, regardless of group or scope. Returns 0 otherwise (1 ops)

### ![Number](Type-Number.png "Number") = signalClk(![String](Type-String.png "String") Name)

Returns 1 if the chip was executed because the signal S was sent to the scope N, regardless of group. Returns 0 otherwise (1 ops)

### ![Number](Type-Number.png "Number") = signalClk(![String](Type-String.png "String") Group)

Returns 1 if the chip was executed because the signal S2 was sent in the group S, regardless of scope. Returns 0 otherwise (1 ops)

### ![Number](Type-Number.png "Number") = signalClk(![String](Type-String.png "String") Group, ![String](Type-String.png "String") Name)

Returns 1 if the chip was executed because the signal S2 was sent in the group S to the scope N. Returns 0 otherwise (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the name of the received signal (4 ops)

### ![String](Type-String.png "String") = nil()

Returns the group name of the received signal (4 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the entity of the chip that sent the signal (4 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the entity ID of the chip that sent the signal. Useful if the entity doesn't exist anymore (4 ops)

### signalSetOnRemove(![String](Type-String.png "String") Name)

Sets the signal that the chip sends when it is removed from the world (10 ops)

### nil()

Clears the signal that the chip sends when it is removed from the world (10 ops)

### signalSend(![String](Type-String.png "String") Name)

Sends signal S to scope N. Additional calls to this function with the same signal will overwrite the old call until the signal is issued (20 ops)

### signalSendDirect(![String](Type-String.png "String") Name)

Sends signal S to the given chip. Multiple calls for different chips do not overwrite each other (10 ops)

### signalSendToPlayer(![String](Type-String.png "String") Name)

Sends signal S to chips owned by the given player, multiple calls for different players do not overwrite each other (20 ops)