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

# Player

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isAdmin()

Is the player an admin? (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isSuperAdmin()

Is the player a super admin? (5 ops)

### ![Vector](Type-Vector.png "Vector") = ![Entity](Type-Entity.png "Entity"):shootPos()

Returns a players shoot position (8 ops)

### ![Vector](Type-Vector.png "Vector") = ![Entity](Type-Entity.png "Entity"):eye()

Gets a players view direction else entity forward direction (8 ops)

### ![Angle](Type-Angle.png "Angle") = ![Entity](Type-Entity.png "Entity"):eyeAngles()

Gets a players view direction (8 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):steamID()

Gets the steam ID of the player (5 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):steamID64()

Gets the Steam Community ID (aka Steam64) of the given player (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):armor()

Gets the armor of the player (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isCrouch()

Is the player crouching? (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isAlive()

Is the player or NPC alive? (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isFlashlightOn()

Returns 1 if the player has flashlight on, 0 otherwise (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):frags()

Returns the number of kills the player has made (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):deaths()

Returns the number of times the player died (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):team()

Returns the team number a player is on (5 ops)

### ![String](Type-String.png "String") = teamName(![Number](Type-Number.png "Number") Rv1)

Returns the name of the team associated with the team number (5 ops)

### ![Number](Type-Number.png "Number") = teamScore(![Number](Type-Number.png "Number") Rv1)

Returns the score of the team associated with the team number (5 ops)

### ![Number](Type-Number.png "Number") = teamPlayers(![Number](Type-Number.png "Number") Rv1)

Returns the number of players of the team associated with the team number (5 ops)

### ![Number](Type-Number.png "Number") = teamDeaths(![Number](Type-Number.png "Number") Rv1)

Returns the number of deaths of the team associated with the team number (5 ops)

### ![Number](Type-Number.png "Number") = teamFrags(![Number](Type-Number.png "Number") Rv1)

Returns the number of kills of the team associated with the team number (5 ops)

### ![Vector](Type-Vector.png "Vector") = teamColor(![Number](Type-Number.png "Number") Index)

Returns the color of the team associated with the team number (5 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns an array of all teams (10 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyForward()

Is the player pressing their forward key? (default W) (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyLeft()

Is the player pressing their left key? (default A) (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyBack()

Is the player pressing their back key? (default S) (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyRight()

Is the player pressing their right key? (default D) (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyJump()

Is the player pressing their jump key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyAttack1()

Is the player pressing their primary fire key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyAttack2()

Is the player pressing their secondary fire key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyUse()

Is the player pressing their use key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyReload()

Is the player pressing their reload key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyZoom()

Is the player pressing their zoom key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyWalk()

Is the player pressing their walk key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keySprint()

Is the player pressing their sprint key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyDuck()

Is the player pressing their crouch key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyLeftTurn()

Is the player pressing their Look left key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyRightTurn()

Is the player pressing their Look right key? (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):keyPressed(![String](Type-String.png "String") Char)

Is the player pressing the KEY_ enumeration [S]? For example, 'W', 'K', '4', 'COMMA' (2 ops)

### runOnKeys(![Entity](Type-Entity.png "Entity") Ply)

If set to 1, E2 will run when specified player presses/releases their key (20 ops)

### runOnKeys(![Entity](Type-Entity.png "Entity") Ply, ![Number](Type-Number.png "Number") On)

 (20 ops)

### runOnKeys(![Array](Type-Array.png "Array") Plys)

 (20 ops)

### runOnKeys(![Array](Type-Array.png "Array") Plys, ![Number](Type-Number.png "Number") On)

 (20 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the player that pressed/released the key if the E2 was triggered by runOnKeys (1 ops)

### ![Number](Type-Number.png "Number") = keyClk(![Entity](Type-Entity.png "Entity") Ply)

Returns 1 if the E2 was triggered by the player pressing a key or -1 when releasing a key (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the name of the pressed/released key that triggered the E2 (1 ops)

### ![String](Type-String.png "String") = nil()

 (1 ops)

### runOnUse(![Number](Type-Number.png "Number") Value)

If set to 1, E2 will run when a player presses E on the E2 (50 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the player that used the E2, if the E2 was triggered by runOnUse (1 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isTyping()

Is the player typing a message in chat? (1 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):friends()

Returns an array of players on the prop protection friends list (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):trusts(![Entity](Type-Entity.png "Entity") Whom)

Is E2 on the prop protection friends list of E? (2 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):steamFriends()

Returns a Array with E's steam friends on the server E is playing on (15 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):isSteamFriend(![Entity](Type-Entity.png "Entity") Friend)

Returns if the given Entity is a steam friend of the first Entity (15 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):ping()

Returns the latency for player E (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):timeConnected()

Returns a players time connected to a server (5 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):vehicle()

Returns the entity of the vehicle that the specified player is in (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):inVehicle()

Is the player in a vehicle? (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):inNoclip()

Is the player in noclip mode? (5 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):inGodMode()

Returns whether the player has god mode or not (5 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns an array containing all players on the server (10 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns an array containing all admins on the server (10 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns an array containing all super admins on the server (10 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):aimEntity()

Returns the entity that the entity is aiming at (10 ops)

### ![Vector](Type-Vector.png "Vector") = ![Entity](Type-Entity.png "Entity"):aimPos()

Returns the point that the entity is looking at (10 ops)

### ![Vector](Type-Vector.png "Vector") = ![Entity](Type-Entity.png "Entity"):aimNormal()

Returns a normalized directional vector perpendicular to the surface pointed at (10 ops)

### ![Bone](Type-Bone.png "Bone") = ![Entity](Type-Entity.png "Entity"):aimBone()

Returns the bone the player is currently aiming at (10 ops)

### runOnPlayerConnect(![Number](Type-Number.png "Number") Activate)

If set to 0, the chip will no longer run on player connect events, otherwise it makes this chip execute when someone connects. Only needs to be called once, not in every execution (3 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the chip is being executed because of a player connect event. Returns 0 otherwise (3 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the last player to connect. (3 ops)

### runOnPlayerDisconnect(![Number](Type-Number.png "Number") Activate)

If set to 0, the chip will no longer run on player disconnect events, otherwise it makes this chip execute when someone disconnects. Only needs to be called once, not in every execution (3 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the chip is being executed because of a player disconnect event. Returns 0 otherwise (3 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the last player to disconnect. Must be done while in a disconnectClk() as anytime after the player object is gone. (3 ops)

### runOnDeath(![Number](Type-Number.png "Number") Activate)

If set to 0, chip won't run on players dying (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns if the E2 was triggered by a death (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the last time a player died (5 ops)

### ![Number](Type-Number.png "Number") = lastDeathTime(![Entity](Type-Entity.png "Entity") Ply)

Returns the last time given player died (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the last player to die (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the entity that inflicted the last death (5 ops)

### ![Entity](Type-Entity.png "Entity") = lastDeathInflictor(![Entity](Type-Entity.png "Entity") Ply)

Returns the entity that inflicted the given player's last death (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the attacker who killed the last player to die (5 ops)

### ![Entity](Type-Entity.png "Entity") = lastDeathAttacker(![Entity](Type-Entity.png "Entity") Ply)

Returns the attacker who killed the player provided in their last death (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns if the E2 was triggered by a player spawning (5 ops)

### runOnSpawn(![Number](Type-Number.png "Number") Activate)

If set to 0, chip won't run on players spawning (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the last time a player spawned (5 ops)

### ![Number](Type-Number.png "Number") = lastSpawnTime(![Entity](Type-Entity.png "Entity") Ply)

Returns the last time the given player spawned (5 ops)

### ![Entity](Type-Entity.png "Entity") = nil()

Returns the last player to spawn (5 ops)