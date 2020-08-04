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

# Sound

### soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration)

Plays sound from the E2 chip. soundPlay(int Index, int Duration, string Path to File) (25 ops)

### soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration)

Plays sound from the E2 chip. soundPlay(string Index, int Duration, string Path to File) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration)

Plays sound from an entity. soundPlay(string Index, int Duration, string Path to File) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration)

Plays sound from an entity. soundPlay(int Index, int Duration, string Path to File) (25 ops)

### soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from the E2 chip. soundPlay(int Index, int Duration, string Path to File, int FadeTime) (25 ops)

### soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from the E2 chip. soundPlay(string Index, int Duration, string Path to File, int FadeTime) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from an entity. soundPlay(string Index, int Duration, string Path to File, int FadeTime) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from an entity. soundPlay(int Index, int Duration, string Path to File, int FadeTime) (25 ops)

### soundStop(![String](Type-String.png "String") Index)

Stops the sound stored at the string index and removes the entry (5 ops)

### soundStop(![Number](Type-Number.png "Number") Index)

Stops the sound stored at the integer index and removes the entry (5 ops)

### soundStop(![String](Type-String.png "String") Index)

Fades the sound stored at the string index in the integer input's amount of seconds and removes the entry (5 ops)

### soundStop(![Number](Type-Number.png "Number") Index)

Fades the sound stored at the first input's integer index in the second input's amount of seconds and removes the entry (5 ops)

### soundVolume(![String](Type-String.png "String") Index)

soundVolume(string Index, Volume), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![Number](Type-Number.png "Number") Index)

soundVolume(integer Index, Volume), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Volume)

soundVolume(integer Index, Volume, FadeTime), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Volume)

soundVolume(string Index, Volume, FadeTime), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundPitch(![Number](Type-Number.png "Number") Index)

soundPitch(integer Index, integer Pitch) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![String](Type-String.png "String") Index)

soundPitch(string Index, integer Pitch) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Pitch)

soundPitch(string Index, integer Pitch, integer Fadetime) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Pitch)

soundPitch(integer Index, integer Pitch, integer Fadetime) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### nil()

Clears the sound table and stops all sounds (5 ops)

### ![Number](Type-Number.png "Number") = soundDuration(![String](Type-String.png "String") Sound)

soundDuration(string Path to File) Returns the duration of the sound. Note: If the server hasn't the file it returns 60 (5 ops)