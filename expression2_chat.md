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

# Chat

### runOnChat(![Number](Type-Number.png "Number") Activate)

If set to 0, the chip will no longer run on chat events, otherwise it makes this chip execute when someone chats. Only needs to be called once, not in every execution (3 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the chip is being executed because of a chat event. Returns 0 otherwise (3 ops)

### ![Number](Type-Number.png "Number") = chatClk(![Entity](Type-Entity.png "Entity") Ply)

Returns 1 if the chip is being executed because of a chat event by player E. Returns 0 otherwise (3 ops)

### hideChat(![Number](Type-Number.png "Number") Hide)

Hides the chat messages written by E2 owner (3 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the last player to speak (3 ops)

### ![String](Type-String.png "String") = nil()

Returns the last message in the chat log (3 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the time the last message was sent (3 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the last message was sent in the team chat, 0 otherwise (3 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):lastSaid()

Returns what the player E last said (3 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):lastSaidWhen()

Returns when the given player last said something (3 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):lastSaidTeam()

Returns 1 if the last message was sent in the team chat, 0 otherwise (3 ops)