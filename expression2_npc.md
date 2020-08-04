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

# Npc

### ![Entity](Type-Entity.png "Entity"):npcGoWalk(![Vector](Type-Vector.png "Vector") Rv2)

Tells the NPC to walk to position V (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcGoRun(![Vector](Type-Vector.png "Vector") Rv2)

Tells the NPC to run to position V (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcAttack()

Tells the NPC to use their melee attack (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcShoot()

Tells the NPC to shoot their gun (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcFace(![Vector](Type-Vector.png "Vector") Rv2)

This will rotate the NPC to face position V. This is purely aesthetic and can't be used to aim their weapon (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcGiveWeapon()

Gives the NPC an SMG (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcGiveWeapon(![String](Type-String.png "String") Rv2)

Gives the NPC a weapon. Example: E:npcGiveWeapon("pistol"). Other arguments include "ar2", "crowbar", "357", "shotgun", "crossbow", "rpg", "frag", etc. Other such as the bugbait or slam may be buggy (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcStop()

Stops any anything the NPC is doing, including things it decided to do by itself (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):npcGetTarget()

Returns what the npc is currently targeting (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcSetTarget(![Entity](Type-Entity.png "Entity") Ent)

Sets the npcs current target (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcRelationship(![Entity](Type-Entity.png "Entity") Rv2, ![String](Type-String.png "String") Rv3)

Will set the NPC's relationship to the specified entity to the S input, priority N. Priority is any number between 0 and 999. The relationship string can be either "like", "neutral", "hate" or "fear". Same goes for all other relationship functions (5 ops)

### ![Entity](Type-Entity.png "Entity"):npcRelationship(![String](Type-String.png "String") Rv2, ![String](Type-String.png "String") Rv3)

Same as E:npcRelationship(entity,string,number), but sets relationship to an entire class specified by the first string. Example: "npc_manhack", "prop_physics" (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):npcRelationshipByOwner(![Entity](Type-Entity.png "Entity") Rv2, ![String](Type-String.png "String") Rv3)

Sets the NPC's relationship to all currently existing NPCs owned by player E. Returns number of entities added to relationships (5 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):npcDisp(![Entity](Type-Entity.png "Entity") Rv2)

Returns the NPC's relationship to entity E (5 ops)