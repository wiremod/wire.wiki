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

# Number

### ![Number](Type-Number.png "Number") = nil()

 (2 ops)

### nil()

 (1.5 ops)

### nil()

 (1.5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.25 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.25 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.25 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1.25 ops)

### ![Number](Type-Number.png "Number") = nil()

 (0.5 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = nil()

 (1 ops)

### ![Number](Type-Number.png "Number") = min(![Number](Type-Number.png "Number"))

Returns the lowest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = min(![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"))

Returns the lowest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = min(![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"))

Returns the lowest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = max(![Number](Type-Number.png "Number"))

Returns the highest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = max(![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"))

Returns the highest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = max(![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"))

Returns the highest value Argument (1 ops)

### ![Number](Type-Number.png "Number") = isfinite(![Number](Type-Number.png "Number") Value)

 (2 ops)

### ![Number](Type-Number.png "Number") = isinf(![Number](Type-Number.png "Number") Value)

Returns 1 if given value is a positive infinity or -1 if given value is a negative infinity; otherwise 0. (2 ops)

### ![Number](Type-Number.png "Number") = isnan(![Number](Type-Number.png "Number") Value)

Returns 1 if given value is not a number (NaN); otherwise 0. (2 ops)

### ![Number](Type-Number.png "Number") = abs(![Number](Type-Number.png "Number") Value)

Returns the Magnitude of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = ceil(![Number](Type-Number.png "Number") Rv1)

Rounds the Argument up to the nearest Integer (2 ops)

### ![Number](Type-Number.png "Number") = ceil(![Number](Type-Number.png "Number") Value)

Rounds Argument 1 up to Argument 2's decimal precision (2 ops)

### ![Number](Type-Number.png "Number") = floor(![Number](Type-Number.png "Number") Rv1)

Rounds the Argument down to the nearest Integer (2 ops)

### ![Number](Type-Number.png "Number") = floor(![Number](Type-Number.png "Number") Value)

Rounds Argument 1 down to Argument 2's decimal precision (2 ops)

### ![Number](Type-Number.png "Number") = round(![Number](Type-Number.png "Number") Rv1)

Rounds the Argument to the nearest Integer (2 ops)

### ![Number](Type-Number.png "Number") = round(![Number](Type-Number.png "Number") Value)

Rounds Argument 1 to Argument 2's decimal precision (2 ops)

### ![Number](Type-Number.png "Number") = int(![Number](Type-Number.png "Number") Rv1)

Returns the Integer part of the Argument (always rounds towards zero) (2 ops)

### ![Number](Type-Number.png "Number") = frac(![Number](Type-Number.png "Number") Rv1)

Returns the Fractional part (decimal places) of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = mod(![Number](Type-Number.png "Number"))

Modulo, returns the Remainder after Argument 1 has been divided by Argument 2. Note "mod(-1, 3) = -1" (2 ops)

### ![Number](Type-Number.png "Number") = wrap(![Number](Type-Number.png "Number"))

Performs (n1 + n2) % (n2 * 2) - n2 (2 ops)

### ![Number](Type-Number.png "Number") = clamp(![Number](Type-Number.png "Number"), ![Number](Type-Number.png "Number"))

If Arg1 = Arg3 (max) returns Arg3; otherwise returns Arg1 (2 ops)

### ![Number](Type-Number.png "Number") = inrange(![Number](Type-Number.png "Number") Value, ![Number](Type-Number.png "Number") Min)

Returns 1 if N is in the interval [N2; N3], 0 otherwise. This means it is equivalent to ((N2 <= N) & (N <= N3)) (2 ops)

### ![Number](Type-Number.png "Number") = sign(![Number](Type-Number.png "Number"))

Returns the sign of argument (-1,0,1) [sign(N) = N / abs(N) ] (2 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns a random floating-point number between 0 and 1 [0 <= x < 1 ] (2 ops)

### ![Number](Type-Number.png "Number") = random(![Number](Type-Number.png "Number"))

Returns a random floating-point number between 0 and the specified value [0 <= x < a ] (2 ops)

### ![Number](Type-Number.png "Number") = random(![Number](Type-Number.png "Number"))

Returns a random floating-point number between the specified interval [a <= x < b ] (2 ops)

### ![Number](Type-Number.png "Number") = randint(![Number](Type-Number.png "Number"))

Returns a random integer from 1 to the specified value [1 <= x <= a ] (2 ops)

### ![Number](Type-Number.png "Number") = randint(![Number](Type-Number.png "Number"))

Returns a random integer in the specified interval [a <= x <= b ] (2 ops)

### ![Number](Type-Number.png "Number") = sqrt(![Number](Type-Number.png "Number"))

Returns the Square Root of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = cbrt(![Number](Type-Number.png "Number"))

Returns the Cube Root of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = root(![Number](Type-Number.png "Number"))

Returns the Nth Root of the first Argument (2 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns Euler's Constant (2 ops)

### ![Number](Type-Number.png "Number") = exp(![Number](Type-Number.png "Number"))

Returns e to the power of the Argument (same as e()^N but shorter and faster this way) (2 ops)

### ![Vector2](Type-Vector2.png "Vector2") = frexp(![Number](Type-Number.png "Number") X)

Returns the mantissa and exponent of the given floating-point number as a vector2 (X component holds a mantissa, and Y component holds an exponent) (2 ops)

### ![Number](Type-Number.png "Number") = ln(![Number](Type-Number.png "Number"))

Returns the logarithm to base e of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = log2(![Number](Type-Number.png "Number"))

Returns the logarithm to base 2 of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = log10(![Number](Type-Number.png "Number"))

Returns the logarithm to base 10 of the Argument (2 ops)

### ![Number](Type-Number.png "Number") = log(![Number](Type-Number.png "Number"))

Returns the logarithm to base Argument 2 of Argument 1 (2 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns a huge constant (infinity) (2 ops)

### ![Number](Type-Number.png "Number") = nil()

Returns the constant PI (2 ops)

### ![Number](Type-Number.png "Number") = toRad(![Number](Type-Number.png "Number"))

Converts Degree angles to Radian angles (2 ops)

### ![Number](Type-Number.png "Number") = toDeg(![Number](Type-Number.png "Number"))

Converts Radian angles to Degree angles (2 ops)

### ![Number](Type-Number.png "Number") = acos(![Number](Type-Number.png "Number"))

Returns the inverse cosine of the argument, in degrees (2 ops)

### ![Number](Type-Number.png "Number") = asin(![Number](Type-Number.png "Number"))

Returns the inverse sine of the argument, in degrees (2 ops)

### ![Number](Type-Number.png "Number") = atan(![Number](Type-Number.png "Number"))

Returns the inverse tangent of the argument, in degrees (2 ops)

### ![Number](Type-Number.png "Number") = atan(![Number](Type-Number.png "Number"))

Returns the inverse tangent of the arguments (arg1 / arg2), in degrees. This function accounts for positive/negative arguments, and arguments at or close to 0 (2 ops)

### ![Number](Type-Number.png "Number") = cos(![Number](Type-Number.png "Number"))

Returns the cosine of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = sec(![Number](Type-Number.png "Number"))

Returns the secant of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = sin(![Number](Type-Number.png "Number"))

Returns the sine of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = csc(![Number](Type-Number.png "Number"))

Returns the cosecant of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = tan(![Number](Type-Number.png "Number"))

Returns the tangent of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = cot(![Number](Type-Number.png "Number"))

Returns the cotangent of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = cosh(![Number](Type-Number.png "Number"))

Returns the hyperbolic cosine of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = sech(![Number](Type-Number.png "Number"))

Returns the hyperbolic secant of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = sinh(![Number](Type-Number.png "Number"))

Returns the hyperbolic sine of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = csch(![Number](Type-Number.png "Number"))

Returns the hyperbolic cosecant of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = tanh(![Number](Type-Number.png "Number"))

Returns the hyperbolic tangent of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = coth(![Number](Type-Number.png "Number"))

Returns the hyperbolic cotangent of N degrees (2 ops)

### ![Number](Type-Number.png "Number") = acosr(![Number](Type-Number.png "Number"))

Returns the inverse cosine of the argument, in radians (2 ops)

### ![Number](Type-Number.png "Number") = asinr(![Number](Type-Number.png "Number"))

Returns the inverse sine of the argument, in radians (2 ops)

### ![Number](Type-Number.png "Number") = atanr(![Number](Type-Number.png "Number"))

Returns the inverse tangent of the argument, in radians (2 ops)

### ![Number](Type-Number.png "Number") = atanr(![Number](Type-Number.png "Number"))

Returns the inverse tangent of the arguments (arg1 / arg2), in radians. This function accounts for positive/negative arguments, and arguments at or close to 0 (2 ops)

### ![Number](Type-Number.png "Number") = cosr(![Number](Type-Number.png "Number"))

Returns the cosine of N radians (2 ops)

### ![Number](Type-Number.png "Number") = secr(![Number](Type-Number.png "Number"))

Returns the secant of N radians (2 ops)

### ![Number](Type-Number.png "Number") = sinr(![Number](Type-Number.png "Number"))

Returns the sine of N radians (2 ops)

### ![Number](Type-Number.png "Number") = cscr(![Number](Type-Number.png "Number"))

Returns the cosecant of N radians (2 ops)

### ![Number](Type-Number.png "Number") = tanr(![Number](Type-Number.png "Number"))

Returns the tangent of N radians (2 ops)

### ![Number](Type-Number.png "Number") = cotr(![Number](Type-Number.png "Number"))

Returns the cotangent of N radians (2 ops)

### ![Number](Type-Number.png "Number") = coshr(![Number](Type-Number.png "Number"))

Returns the hyperbolic cosine of N radians (2 ops)

### ![Number](Type-Number.png "Number") = sechr(![Number](Type-Number.png "Number"))

Returns the hyperbolic secant of N radians (2 ops)

### ![Number](Type-Number.png "Number") = sinhr(![Number](Type-Number.png "Number"))

Returns the hyperbolic sine of N radians (2 ops)

### ![Number](Type-Number.png "Number") = cschr(![Number](Type-Number.png "Number"))

Returns the hyperbolic cosecant of N radians (2 ops)

### ![Number](Type-Number.png "Number") = tanhr(![Number](Type-Number.png "Number"))

Returns the hyperbolic tangent of N radians (2 ops)

### ![Number](Type-Number.png "Number") = cothr(![Number](Type-Number.png "Number"))

Returns the hyperbolic cotangent of N radians (2 ops)

### ![String](Type-String.png "String") = toString(![Number](Type-Number.png "Number") Number)

Formats a number as a string. (Numbers may be concatenated into a string without using this function) (15 ops)

### ![String](Type-String.png "String") = ![Number](Type-Number.png "Number"):toString()

Formats a number as a string. (Numbers may be concatenated into a string without using this function) (15 ops)

### ![String](Type-String.png "String") = toString(![Number](Type-Number.png "Number") Number)

Formats a number as a string, using argument 2 as the base. i.e. using 16 for base would convert the number to hex (25 ops)

### ![String](Type-String.png "String") = ![Number](Type-Number.png "Number"):toString(![Number](Type-Number.png "Number") Base)

Formats a number as a string, using argument 2 as the base. i.e. using 16 for base would convert the number to hex (25 ops)