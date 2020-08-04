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

# Timer

### interval(![Number](Type-Number.png "Number") Rv1)

Sets a one-time timer with name "interval" and delay in milliseconds (minimum delay for timers is 10ms) (20 ops)

### timer(![String](Type-String.png "String") Rv1)

Sets a one-time timer with entered name and delay in milliseconds (20 ops)

### stoptimer(![String](Type-String.png "String") Rv1)

Stops a timer, can stop interval with stoptimer("interval") (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the current execution was caused by the interval (1 ops)

### ![Number](Type-Number.png "Number") = clk(![String](Type-String.png "String") Rv1)

Returns 1 if the current execution was caused by the inserted name (1 ops)

### ![String](Type-String.png "String") = nil()

Returns the name of the timer that caused current execution (1 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns an array of all timers used in the E2 (1 ops)

### nil()

Stops all timers (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the current game time since server-start in seconds (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the current real time since server-start in seconds (1 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns a highly accurate time (also in seconds) since the server was started. Ideal for benchmarking (1 ops)

### ![Table](Type-Table.png "Table") = nil()

Returns the server's current time and date (10 ops)

### ![Table](Type-Table.png "Table") = date(![Number](Type-Number.png "Number") Time)

Returns the specified unix time (10 ops)

### ![Table](Type-Table.png "Table") = nil()

Returns the server's current time and date in UTC (10 ops)

### ![Table](Type-Table.png "Table") = dateUTC(![Number](Type-Number.png "Number") Time)

Returns the specified unix time in UTC (10 ops)

### ![Number](Type-Number.png "Number") = time(![String](Type-String.png "String") Component)

Returns numerical time/date info from the server. Possible arguments: "year", "month", "day", "hour", "min", "sec", "wday" (weekday, Sunday is 1), "yday" (day of the year), and "isdst" (daylight saving flag 0/1) (10 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the time in seconds (2 ops)

### ![Number](Type-Number.png "Number") = time(![Table](Type-Table.png "Table") Data)

Attempts to construct the time from the data in the given table (same as lua's os.time). The table structure must be the same as in the date() functions. If any values are missing or of the wrong type, that value is ignored (it will be nil) (2 ops)