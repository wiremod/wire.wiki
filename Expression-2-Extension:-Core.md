===Core===
Commands directly related to the E2 itself.

See [[Expression 2: Core]] for function listing.

===Self-Aware===
With entity() you can use Entity-Support to get all the data from the expression-entity. With concmd() you can execute console commands.

Also, the chip has the ability to force itself. Forces aren't dispersed over a certain amount of time, all forces applied to an object within a tick are added up and then applied to the object. Force commands are best used with runOnTick(N) because you won't end up applying more than 1 force per tick and it is easier to do things like defy gravity.

See [[Expression 2: Self-Aware]] for function listing.

===Debug===
Contains various functions for displaying values to the user. print() and hint() allow you to display strings quickly on your screen.

Keep in mind that chat messages can be faked using E:printColorDriver(...) and E:printColorDriver(R). The game will display a warning message when first used on someone by a specific chip.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|print(S) || &nbsp; || Posts ''S'' to the chat area.
|-
|print(...) || &nbsp; || Prints all arguments to the chat area, seperated by a tab. Automatically does toString for you (Can print arrays but not tables). Works just like lua's {{GMWikiG|print}}.
|-
|E:printDriver(S) || [[Type-Number.png]] || Posts a string to the chat of ''E'''s driver. Returns 1 if the text was printed, 0 if not.
|-
|hint(S,N) || &nbsp; || Displays a hint popup with message ''S'' for ''N'' seconds (''N'' being clamped between 0.7 and 7).
|-
|E:hintDriver(S,N) || [[Type-Number.png]] || Displays a hint popup to the driver of vehicle E, with message ''S'' for ''N'' seconds (''N'' being clamped between 0.7 and 7). Same return value as printDriver.
|-
|print(N,S) || &nbsp; || Same as print(''S''), but can make the text show up in different places. ''N'' can be one of the following: _HUD_PRINTCENTER, _HUD_PRINTCONSOLE, _HUD_PRINTNOTIFY, _HUD_PRINTTALK.
|-
|E:printDriver(N,S) || [[Type-Number.png]] || Same as ''E''E:printDriver(''S''), but can make the text show up in different places. ''N'' can be one of the following: _HUD_PRINTCENTER, _HUD_PRINTCONSOLE, _HUD_PRINTNOTIFY, _HUD_PRINTTALK.
|-
|printTable(T) || &nbsp; || Prints a table like the lua function {{GMWikiG|PrintTable}} does, except to the chat area.
|-
|printTable(R) || &nbsp; || Prints an array like the lua function {{GMWikiG|PrintTable}} does, except to the chat area.
|-
|printColor(...) || &nbsp; || Works like {{GMWikiLib|chat|AddText}}(...). Parameters can be any amount and combination of numbers, strings, player entities, color vectors (both 3D and 4D).
|-
|printColor(R) || &nbsp; || Like printColor(...), except taking an array containing all the parameters.
|-
|E:printColorDriver(...) || &nbsp; || Like printColor but prints to the driver of a specified vehicle.
|-
|E:printColorDriver(R) || &nbsp; || Like printColorDriver but takes an array containing all the parameters.
|}

===Timer===
Timer functions are a way to trigger the expression to be run at a given time. These functions let the expression be run continuously without needing triggering from inputs.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|runOnTick(N) || &nbsp; || If set to 1, the expression will execute once every game tick. A tick is 15ms or 66.66/s by default.
|-
|tickClk() || [[Type-Number.png]] || Returns 1 if the current execution was caused by "runOnTick"
|-
|curtime() || [[Type-Number.png]] || Returns the current game time since server-start in seconds*
|-
|realtime() || [[Type-Number.png]] || Returns the current real time since server-start in seconds*
|-
|interval(N) || &nbsp; || Sets a one-time timer with name "interval" and delay in milliseconds (minimum delay for timers is 10ms)
|-
|timer(S,N) || &nbsp; || Sets a one-time timer with entered name and delay in milliseconds
|-
|stoptimer(S) || &nbsp; || Stops a timer, can stop interval with stoptimer("interval")
|-
|clk()	 || [[Type-Number.png]] || Returns 1 if the current execution was caused by the interval timer
|-
|clk(S) || [[Type-Number.png]] || Returns 1 if the current execution was caused by the inserted name
|-
|}
''*'' Both curtime() and realtime() are given to 3 decimal places. Server lag will cause curtime() to slow down, but not realtime().

====Other====
Here are a few other commands which aren't exactly timer functions, but they are related to time.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|curtime() || [[Type-Number.png]] || Returns the time in seconds since the server was started. This can slow down if the server lags.
|-
|realtime() || [[Type-Number.png]] || Returns the time in seconds since the server was started. This does not slow down if the server lags.
|-
|systime() || [[Type-Number.png]] || Returns a highly accurate time (also in seconds) since the server was started. Ideal for benchmarking.
|-
|date() || [[Type-Table.png]] || Returns the server's current time and date, formatted neatly in a table.
|-
|date(N) || [[Type-Table.png]] || Returns the specified unix time, formatted neatly in a table.
|-
|dateUTC() || [[Type-Table.png]] || Returns the server's current time and date, formatted neatly in a table, in UTC.
|-
|dateUTC(N) || [[Type-Table.png]] || Returns the specified unix time, formatted neatly in a table, in UTC.
|-
|time() || [[Type-Number.png]] || Returns the server's current unix time.
|-
|time(T) || [[Type-Number.png]] || Converts a table of data (with the same table structure as the date() function above returns; not all values are required) into unix time.
|-
|}

===Unit Conversion===
All conversions are precise so it is recommended to round the result if it is going to be displayed (round()).

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|toUnit(S,N) || [[Type-Number.png]] || Converts default garrysmod units to specified units
|-
|fromUnit(S,N) || [[Type-Number.png]] || Converts specified units to default garrysmod units
|-
|convertUnit(S,S,N) || [[Type-Number.png]] || Converts between two units
|-
|}

====Units====
{|style="background:#E6E6FA"
!align="left" width="50"| Length
!align="left" width="1000"| Description
|-
|'''u''' || '''garrysmod units (default)'''
|-
|mm || millimeters
|-
|cm || centimeters
|-
|dm || decimeters
|-
|m || meters
|-
|km || kilometers
|-
|in || inches
|-
|ft || feet
|-
|yd || yards
|-
|mi || miles
|-
|nmi || nautical miles
|-
|}

{|style="background:#E6E6FA"
!align="left" width="50"| Speed
!align="left" width="1000"| Description
|-
|'''u/s''' || '''garrysmod units per second (default)'''
|-
|u/x || garrysmod units per time unit
|-
|m/s || meters per second
|-
|km/h || kilometers per hour
|-
|in/s || inches per second
|-
|mi/h || miles per hour
|-
|mph || miles per hour (more commonly used than mi/h)
|-
|knots || knots (correct term for nautical miles per hour)
|-
|mach || mach (times speed of sound)
|-
|mm/x || millimeters per time unit
|-
|cm/x || centimeters per time unit
|-
|dm/x || decimeters per time unit
|-
|m/x || meters per time unit
|-
|km/x || kilometers per time unit
|-
|in/x || inches per time unit
|-
|ft/x || feet per time unit
|-
|yd/x || yards per time unit
|-
|mi/x || miles per time unit
|-
|nmi/x || nautical miles per time unit
|-
| || '''substitute x for s (per second), m (per minute) or h (per hour)'''
|-
|}

{|style="background:#E6E6FA"
!align="left" width="50"| Weight
!align="left" width="1000"| Description
|-
|g || grams
|-
|'''kg''' || '''kilograms (default)'''
|-
|t || tons
|-
|oz || ounces
|-
|lb || pounds
|-
|}

=== Server Information ===

'''Developed by:''' Beer

The following functions allow you to get various information about the server, such as the current map name, gamemode, etc.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|map() || [[Type-String.png]] || Returns the current map name
|-
|hostname() || [[Type-String.png]] || Returns the Name of the server
|-
|isLan() || [[Type-Number.png]] || Returns 1 if lan mode is enabled
|-
|gamemode() || [[Type-String.png]] || Returns the name of the current gamemode
|- 
|gravity() || [[Type-Number.png]] || Returns gravity for players (in the negative z direction)
|- 
|propGravity() || [[Type-Vector.png]] || Returns gravity for props
|- 
|airDensity() || [[Type-Number.png]] || Returns air density (affects how drag slows down props)
|- 
|maxFrictionMass() || [[Type-Number.png]] || Returns how much friction influences props throughout the server
|- 
|minFrictionMass() || [[Type-Number.png]] || Returns how much  friction influences props throughout the server
|- 
|speedLimit() || [[Type-Number.png]] || Returns the speed limit
|- 
|angSpeedLimit() || [[Type-Number.png]] || Returns the angular speed limit
|-
|tickInterval() || [[Type-Number.png]] || Returns the time (in seconds) between each server tick.
|- 
|E:ping() || [[Type-Number.png]] || Returns the latency for player ''E''
|-
|isSinglePlayer() || [[Type-Number.png]] || Returns 1 if singleplayer, 0 if multiplayer
|- 
|isDedicated() || [[Type-Number.png]] || Returns 1 if server is dedicated, 0 if it is not
|- 
|numPlayers() || [[Type-Number.png]] || Returns the number of players currently in the server
|- 
|maxPlayers() || [[Type-Number.png]] || Returns the max number of players allowed in the server
|-
|maxOfType(S) || [[Type-Number.png]] || Returns the maximum allowed of a certain type of entity, i.e. maxOfType("wire_thrusters").  Returns 0 if you enter an invalid parameter.
|-
|playerDamage() || [[Type-Number.png]] || Returns 1 if player vs player damage is enabled on the server
|-
|convar(S) || [[Type-String.png]] || Returns a clientside convar's setting.
|-
|convarnum(S) || [[Type-Number.png]] || Returns a clientside convar's setting.
|-
|time(S) || [[Type-Number.png]] || Returns numerical time/date info from the server. Possible arguments: '''"year"''', '''"month"''', '''"day"''', '''"hour"''', '''"min"''', '''"sec"''', '''"wday"''' (weekday, Sunday is 1), '''"yday"''' (day of the year), and '''"isdst"''' (daylight saving flag 0/1)
|}

: {{tip|To get a list of all possible parameters for maxOfType(), open the console and type "find sbox_max".  If you need "sbox_maxragdolls", you can simply pass "ragdolls" in the function.}} 

=== Chat ===

'''Developed by:''' ZeikJT & Gwahir

The following functions are for reading the chat log. This is similar to the text receiver.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|runOnChat(N) || &nbsp; || If ''N'' == 0, the chip will no longer run on chat events, otherwise it makes this chip execute when someone chats. Only needs to be called once, not in every execution.
|-
|chatClk() || [[Type-Number.png]] || Returns 1 if the chip is being executed because of a chat event. Returns 0 otherwise.
|-
|chatClk(E) || [[Type-Number.png]] || Returns 1 if the chip is being executed because of a chat event by player ''E''. Returns 0 otherwise.
|-
|hideChat(N) || &nbsp; || If ''N'' != 0, hide the chat message that is currently being processed.
|-
|lastSpoke() || [[Type-Entity.png]] || Returns the last player to speak.
|-
|lastSaid() || [[Type-String.png]] || Returns the last message in the chat log.
|-
|lastSaidWhen() || [[Type-Number.png]] || Returns the time the last message was sent.
|-
|lastSaidTeam() || [[Type-Number.png]] || Returns 1 if the last message was sent in the team chat, 0 otherwise.
|-
|E:lastSaid() || [[Type-String.png]] || Returns what the player ''E'' last said.
|-
|E:lastSaidWhen() || [[Type-Number.png]] || Returns when the given player last said something.
|-
|E:lastSaidTeam() || [[Type-Number.png]] || Returns 1 if the last message was sent in the team chat, 0 otherwise.
|}

===Global Variables===
'''Developed by:''' Divran (Original idea by ZeikJT)

Global variables are a way to exchange data between two expression chips without the need for any wiring at all.

All variables in a non-shared table will automatically be removed if you disconnect from the server. Remember that variables in a shared table will not automatically be removed, so don't spam too many of them.

Shared means that any E2 can access the globals, not only your own. Non-shared allows only your own E2's to access your globals.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|''''New' syntax''' || &nbsp; || The new syntax. Supports ''any'' type.
|-
|'''Getting the gtable''' || &nbsp; || Get the gtable with which you use the regular table get and set syntax: "G[index,type]"
|-
|gTable(S) || GT || Returns a non-shared gtable with the group ''S'' 
|-
|gTable(S,N) || GT || Returns a gtable with the group ''S''. ''N'' determines whether or not it is shared.  Remember that there are two tables: one which is shared and one which is not; values do not transition between the two.
|-
|gTableSafe(N) || GT || Returns a safe gtable which group is a numerical hash created from the code of the E2 itself. This is very useful in multiplayer games, as it makes it impossible to edit the code in order to cheat (by giving yourself infinite health or ammo etc) since the cheater will then be joining a different group (edited E2 means different hash).
Note that the hash ignores comments, so editing the comments in your E2 won't change the group.
|-
|'''Removing''' || &nbsp; || Remove variables & clear tables
|-
|GT:remove*(S) || * || Removes and returns the variable of the type ''*'' at the index ''S''
|-
|GT:clear() || - || Clears the table ''GT''
|-
|gRemoveAll*() || - || Removes all variables of the type ''*'' in your non-shared table.
|-
|gRemoveAll*(S) || - || Removes all variables of the type ''*'' in your non-shared table in group ''S''.
|-
|gRemoveAll() || - || Resets the entire non-shared table (ie ALL your variables in every group)
|-
|''''Old' syntax''' || &nbsp; || The old syntax. Only supports strings, numbers, vectors, angles and entities. Use the first three letters when specifying type. These functions are NOT recommended. Use the new syntax instead.
|-
|''' Group control ''' || &nbsp; || Change group & share or stop sharing your variables
|-
|gSetGroup(S) || - || Sets the E2's current group. Does persist.
|-
|gGetGroup() || S || Gets the E2's current group.
|-
|gShare(N) || - || Sets wether or not you want to share the variables. (1/0) Remember that there are two tables for each group: one which is shared and one which is not; values do not transition between the two.
|-
|gGetShare() || N || Returns 1/0
|-
|gResetGroup() || - || Resets the group back to "default".
|-
|''' Getting and setting ''' || &nbsp; || Save & load variables
|-
|gSet*(S,*) || - || Sets a variable of the type ''*'' at index ''S'' in the current group.
|-
|gGet*(S) || * || Gets a variable of the type ''*'' from index ''S'' in the current group.
|-
|gSet*(N,*) || - || Exactly the same as "gSet*(N:toString(),*)"
|-
|gGet*(N) || - || Exactly the same as "gGet*(N:toString())"
|-
|''' Removing ''' || &nbsp; || Remove variables & clear tables
|-
|gDelete*(S) || * || Removes and returns the variable of the type ''*'' at the index ''S'' in the current group.
|-
|gDelete*(N) || * || Exactly the same as gDelete*(N:toString())
|-
|gDeleteAll*() || - || Exactly the same as gRemoveAll*(S) (Except it removes in the group set by gSetGroup instead of using the group as an argument) (Remember that this function is only for compatibility)
|}

===Signals===
'''Developed by:''' Gwahir, TomyLobo

These functions allow you to remotely execute exp2 chips, provided that chip is set to receive the given signal


=====Scope=====

Signals are restricted to certain scopes (only you, anyone, only others) (0,1,2)

Simplified, true = anyone, false = only you.  

Scopes are used to restrict both who can receive your signal and who's signal you can receive.

Scopes are always relative to the owner of the chip.  So if player A sends to scope 1 and player B only receives from scope 0, he/she won't receive it, but player B will receive it with scopes 1 or 2


=====Group=====

Set the chip's group with signalSetGroup(S) before calling the related runOnSignal, sendSignal, or signalSetOnRemove function

The chip's signal group is always "default" at the start of every execution.

runOnSignal() will subscribe to the given signal within the current group, this applies to sent signals as well.

Any signal the chip receives will run the chip regardless of its current group (so long as it subscribed to the signal and group of the sent signal)


A chip will never run because of a signal it sent itself.

Signals are issued 10ms after the first unissued signal was sent.<br />
There can only ever be one unissued signal/group combination per receiver in each scope.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|signalSetGroup(S) || &nbsp; || Sets the E-2's current signal group to ''S'', this is applied during runOnSignal, signalSend, and signalSetOnRemove calls, so call it first.
|-
|signalGetGroup() || [[Type-String.png]] || Gets the E-2's current signal group
|-
|runOnSignal(S,N,N2) || &nbsp; || If ''N2'' == 0 the chip will no longer run on this signal, otherwise it makes this chip execute when signal ''S'' is sent by someone in scope ''N''.
|-
|signalClk() || [[Type-Number.png]] || Returns 1 if the chip was executed because of any signal, regardless of name, group or scope. Returns 0 otherwise.
|-
|signalClk(S) || [[Type-Number.png]] || Returns 1 if the chip was executed because the signal ''S'' was sent, regardless of group or scope. Returns 0 otherwise.
|-
|signalClk(S,N) || [[Type-Number.png]] || Returns 1 if the chip was executed because the signal ''S'' was sent to the scope ''N'', regardless of group. Returns 0 otherwise.
|-
|signalClk(S,S2) || [[Type-Number.png]] || Returns 1 if the chip was executed because the signal ''S2'' was sent in the group ''S'', regardless of scope. Returns 0 otherwise.
|-
|signalClk(S,S2,N) || [[Type-Number.png]] || Returns 1 if the chip was executed because the signal ''S2'' was sent in the group ''S'' to the scope ''N''. Returns 0 otherwise.
|-
|signalName() || [[Type-String.png]] || Returns the name of the received signal.
|-
|signalGroup() || [[Type-String.png]] || Returns the group name of the received signal.
|-
|signalSender() || [[Type-Entity.png]] || Returns the entity of the chip that sent the signal.
|-
|signalSenderId() || [[Type-Number.png]] || Returns the entity ID of the chip that sent the signal. Useful if the entity doesn't exist anymore.
|-
|signalSetOnRemove(S,N) || &nbsp; || Sets the signal that the chip sends when it is removed from the world.
|-
|signalClearOnRemove() || &nbsp; || Clears the signal that the chip sends when it is removed from the world.
|-
|signalSend(S,N) || &nbsp; || Sends signal ''S'' to scope ''N''. Additional calls to this function with the same signal will overwrite the old call until the signal is issued.
|-
|signalSendDirect(S,E) || &nbsp; || Sends signal S to the given chip. Multiple calls for different chips do not overwrite each other.
|-
|signalSendToPlayer(S,E) || &nbsp; || sends signal S to chips owned by the given player, multiple calls for different players do not overwrite each other
|}

===Data Signals===
'''Developed by:''' Divran

This extension allows you to transmit data and execute E2s remotely.

Remember: When sending a table or array, it only sends the table reference. This means that if you then edit the table back on the first E2, the table will also be edited on the second E2. To fix this, if needed, use the clone() function before or after sending.

=====Scope=====
As mentioned above, you can set the scope of the E2 itself in order to choose which signals it should allow.
If you set the scope of the E2 itself, the following will happen:
* 0: Only allow signals from E2s you own.
* 1: Allow signals from E2s you own and from people in your prop protection friends list.
* 2: Allow signals from anyone.

You can also choose which scope to send a signal to when you call the send functions.
If you choose the scope while calling the function, the following will happen:
* 0: Only send to your E2s.
* 1: Send to your E2s and the people who have you in their prop protection friends list.
* 2: Send to everyone.

The default scope is 0.

=====Group=====
When I said "send to everyone" above, I didn't mean every single E2 on the map. It sends to everyone in a specific group.
You can change the group of the E2 at any time, and you can specify which group to send a signal to.
The E2 is not in a group by default, and you must join a group in order to receive any non-direct signals.

=====Signal Names=====
Signal names serve no other purpose than to identify the signal so that the recieving E2 can know what to do with the data.
Note that ''*'' can be replaced by any variable type.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|'''Sending''' || &nbsp; || Sending signals with data to other E2s.
|-
|dsSendDirect(S,E,*) || [[Type-Number.png]] || Sends the data ''*'' directly to the E2 ''E'', with the signal name ''S''. Returns 1 if successful.
|-
|dsSendDirect(S,R,*) || [[Type-Number.png]] || Sends the data ''*'' directly to all E2s in the array ''R'', with the signal name ''S''. Returns 0 if any one of the signals were unsuccessful.
|-
|dsSend(S1,S2,*) || [[Type-Number.png]] || Sends the data ''*'' to all E2s in the same scope as the E2 and group ''S2'', with the signal name ''S1''. Returns 0 if any one of the signals were unsuccessful.
|-
|dsSend(S1,S2,N,*) || [[Type-Number.png]] || Sends the data ''*'' to all E2s in the group ''S2'' and the scope ''N'', with the signal name ''S1''. Returns 0 if any one of the signals were unsuccessful.
|-
|'''Receiving''' || &nbsp; || Functions used to get data from the received signal.
|-
|dsClk() || [[Type-Number.png]] || Returns 1 if the current execution was caused by ANY datasignal. Returns 0 otherwise.
|-
|dsClk(S) || [[Type-Number.png]] || Returns 1 if the current execution was caused by a signal with the signal name ''S''. Returns 0 otherwise.
|-
|dsClkName() || [[Type-String.png]] || Returns the name of the datasignal which caused the current execution. Returns an empty string if no datasignal caused the current execution.
|-
|dsGet*() || * || Returns the recieved data. Example: dsGetNumber(), dsGetString(), dsGetVector()
|-
|dsGetType() || [[Type-String.png]] || Returns the type of the recieved data.
|-
|dsGetSender() || [[Type-Entity.png]] || Returns the E2 which sent the signal.
|-
|dsGetGroup() || [[Type-String.png]] || Returns the name of the group the signal was sent from.
|-
|'''Grouping''' || &nbsp; || Set/Get the Group/Scope of the E2
|-
|dsJoinGroup(S) || - || Joins the group ''S''. The E2 will now receive signals sent in this group, as well as any other groups the E2 is in.
|-
|dsLeaveGroup(S) || - || Leaves the group ''S''. The E2 will no longer receive signals sent in this group.
|-
|dsClearGroups() || - || Leave all groups. The E2 will no longer receive any signals at all, except dsSendDirect signals.
|-
|dsGetGroups() || [[Type-Array.png]] || Returns an array with the names of all groups the E2 is currently in.
|-
|dsSetScope(N) || - || Sets the scope of the E2 to ''N''. See above for what setting the scope does.
|-
|dsGetScope() || [[Type-Number.png]] || Returns the scope the E2 is currently in.
|-
|'''Probing''' || &nbsp; || Check which E2s would have recieved this signal, if it had been sent.
|-
|dsProbe(S) || [[Type-Array.png]] || Returns an array of the E2s which would have recieved a signal if you had sent it to the group ''S'' and the E2s scope.
|-
|dsProbe(S,N) ||  [[Type-Array.png]] || Returns an array of the E2s which would have recieved a signal if you had sent it to the group ''S'' and the scope ''N''.
|}