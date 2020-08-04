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

# Files

### fileLoad(![String](Type-String.png "String") Filename)

Loads specified file to the server (20 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the file can be loaded (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether or not the file has been loaded onto the server (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether a file is currently uploading (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the status of the upload in progress. Returns one of _FILE_UNKNOWN, _FILE_OK, _FILE_TIMEOUT, _FILE_404 or _FILE_TRANSFER_ERROR (5 ops)

### ![String](Type-String.png "String") = nil()

Returns the name of the last uploaded file, or an empty string if there is no currently uploaded file (5 ops)

### ![String](Type-String.png "String") = nil()

Returns the contents of the last uploaded file, or an empty string if there is no currently uploaded file (10 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the maximum file size that can be uploaded or downloaded. Default is 300 KiB (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the file can be written (5 ops)

### fileWrite(![String](Type-String.png "String") Filename)

Writes string data to the file overwriting it (20 ops)

### fileAppend(![String](Type-String.png "String") Filename)

Adds string data to the end of the file (20 ops)

### fileList(![String](Type-String.png "String") Dir)

Returns an array of file names that have been loaded (20 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns 1 if the file list can be uploaded to the server (5 ops)

### ![Number](Type-Number.png "Number") = nil()

If the list has been loaded and it is called, it will return 1. Any time after that until a new list is loaded it will return 0 (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether a list is currently uploading (5 ops)

### ![Array](Type-Array.png "Array") = nil()

Returns the contents of the last uploaded list (5 ops)

### runOnFile(![Number](Type-Number.png "Number") Active)

Specifies whether the E2 will run when a file finishes uploading (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether the execution was run because a file finished uploading (5 ops)

### ![Number](Type-Number.png "Number") = fileClk(![String](Type-String.png "String") Filename)

Returns whether the execution was run because a file finished uploading and was that file of a specific file name (5 ops)

### runOnList(![Number](Type-Number.png "Number") Active)

Specifies whether the E2 will run when a list finishes uploading (5 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns whether the execution was run because a list was uploaded to the server (5 ops)

### ![Number](Type-Number.png "Number") = fileListClk(![String](Type-String.png "String") Dir)

Returns whether the execution was run because a list with specified name was uploaded to the server (5 ops)