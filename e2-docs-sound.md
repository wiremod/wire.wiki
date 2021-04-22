[[Jump to table of contents|#table-of-contents]]

# Sound

### soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from the E2 chip. soundPlay(string Index, int Duration, string Path to File) (25 ops)

### soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from the E2 chip. soundPlay(int Index, int Duration, string Path to File) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from an entity. soundPlay(int Index, int Duration, string Path to File) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path)

Plays sound from an entity. soundPlay(string Index, int Duration, string Path to File) (25 ops)

### soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path, ![Number](Type-Number.png "Number") Fade)

Plays sound from the E2 chip. soundPlay(int Index, int Duration, string Path to File, int FadeTime) (25 ops)

### soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path, ![Number](Type-Number.png "Number") Fade)

Plays sound from the E2 chip. soundPlay(string Index, int Duration, string Path to File, int FadeTime) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path, ![Number](Type-Number.png "Number") Fade)

Plays sound from an entity. soundPlay(string Index, int Duration, string Path to File, int FadeTime) (25 ops)

### ![Entity](Type-Entity.png "Entity"):soundPlay(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Duration, ![String](Type-String.png "String") Path, ![Number](Type-Number.png "Number") Fade)

Plays sound from an entity. soundPlay(int Index, int Duration, string Path to File, int FadeTime) (25 ops)

### soundStop(![Number](Type-Number.png "Number") Index)

Stops the sound stored at the integer index and removes the entry (5 ops)

### soundStop(![String](Type-String.png "String") Index)

Stops the sound stored at the string index and removes the entry (5 ops)

### soundStop(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Fadetime)

Fades the sound stored at the string index in the integer input's amount of seconds and removes the entry (5 ops)

### soundStop(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Fadetime)

Fades the sound stored at the first input's integer index in the second input's amount of seconds and removes the entry (5 ops)

### soundVolume(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Volume)

soundVolume(integer Index, Volume), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Volume)

soundVolume(string Index, Volume), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Volume, ![Number](Type-Number.png "Number") Fadetime)

soundVolume(string Index, Volume, FadeTime), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundVolume(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Volume, ![Number](Type-Number.png "Number") Fadetime)

soundVolume(integer Index, Volume, FadeTime), where Volume is a number between 0 and 1. Default Volume is 1 (5 ops)

### soundPitch(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Pitch)

soundPitch(string Index, integer Pitch) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Pitch)

soundPitch(integer Index, integer Pitch) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![Number](Type-Number.png "Number") Index, ![Number](Type-Number.png "Number") Pitch, ![Number](Type-Number.png "Number") Fadetime)

soundPitch(integer Index, integer Pitch, integer Fadetime) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPitch(![String](Type-String.png "String") Index, ![Number](Type-Number.png "Number") Pitch, ![Number](Type-Number.png "Number") Fadetime)

soundPitch(string Index, integer Pitch, integer Fadetime) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave (5 ops)

### soundPurge()

Clears the sound table and stops all sounds (5 ops)

### ![Number](Type-Number.png "Number") = soundDuration(![String](Type-String.png "String") Sound)

soundDuration(string Path to File) Returns the duration of the sound. Note: If the server hasn't the file it returns 60 (5 ops)
