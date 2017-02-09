#Numbers

##Operators
| Usage | R | Description |
|---:|---|:---|
|N + N | N | Addition|
|N - N | N | Subtraction |
|N * N | N | Multiplication|
|N / N | N | Division|
|N ^ N | N | Exponentiation (N to the power of N) |
|N % N | N | Modulo, returns the Remainder after Argument 1 has been divided by Argument 2. Note "-1 % 3 = 2"|
|A = B | N | Assignment (set A equal to B)|
|A++ | N | Assignment adding 1 (increases A by 1, same as "A += 1")|
|A--  | N | Assignment subtracting 1 (decreases A by 1, same as "A -= 1")|
|A += B | N | Assignment using addition (increases A by B, same as "A = (A + B)")|
|A -= B | N | Assignment using subtraction (decreases A by B, same as "A = (A - B)")|
|A /= B | N | Assignment using division |
|A %= B | N | Assignment using modulo|
|A ^= B | N | Assignment using exponentiation  |
|A == B | N | Returns 1 if A is equal to B|
|A != B | N | Returns 1 if A is not equal to B|
|A > B | N | Returns 1 if A is greater than B|
|A < B | N | Returns 1 if A is less than B|
|A >= B | N | Returns 1 if A is greater or equal to B|
|A <= B | N | Returns 1 if A is less than or equal to B|

##Mathematical Functions

| Usage | R | Description |
|---:|---|:---|
|min(N,N) | N | Returns the lowest value Argument|
|min(N,N,N) | N | Returns the lowest value Argument|
|min(N,N,N,N) | N | Returns the lowest value Argument|
|max(N,N) | N | Returns the highest value Argument|
|max(N,N,N) | N | Returns the highest value Argument|
|max(N,N,N,N) | N | Returns the highest value Argument|
|isinfinite(N) | N | Returns true (1) if given value is a finite number; otherwise false (0) |
|isinf(N) | N | Returns 1 if given value is a positive infinity or -1 if given value is a negative infinity; otherwise 0|
|isnan(N) | N | Returns true (1) if given value is not a number (NaN); otherwise false (0)|
|abs(N) | N | Returns the Magnitude of the Argument|
|ceil(N) | N | Rounds the Argument up to the nearest Integer|
|ceil(N,N) | N | Rounds Argument 1 up to Argument 2's decimal precision|
|floor(N) | N | Rounds the Argument down to the nearest Integer|
|floor(N,N) | N | Rounds Argument 1 down to Argument 2's decimal precision|
|round(N) | N | Rounds the Argument to the nearest Integer|
|round(N,N) | N |  Rounds Argument 1 to Argument 2's decimal precision|
|int(N) | N | Returns the Integer part of the Argument (same as floor(N))|
|frac(N) | N | Returns the Fractional part of the Argument (same as N - floor(N))|
|mod(N, N) | N | Modulo, returns the Remainder after Argument 1 has been divided by Argument 2. Note "mod(-1, 3) = -1"|
|wrap(N, N) | N | Wraps a number between positive and negative values of the 2nd argument. Example: wrap(Angle, 180) to normalize a angle between -180 and 180|
|clamp(N1,N2,N3) | N | If N1 <= N2 (min) returns N2; If N1 >= N3 (max) returns N3; otherwise returns N1.|
|inrange(N1,N2,N3) | N | Returns 1 if N1 is in the interval [N2;N3], 0 otherwise. This means it is equivalent to `((N2 <= N) & (N <= N3))`|
|sign(N) | N | Returns the sign of argument (-1,0,1) `sign(N) = N / abs(N)`|
|random() | N | Returns a random floating-point number between 0 and 1 `0 <= x < 1`|
|random(N) | N | Returns a random floating-point number between 0 and the specified value `0 <= x < a`|
|random(N,N) | N | Returns a random floating-point number between the specified interval `a <= x < b `|
|randint(N) | N | Returns a random integer from 1 to the specified value `1 <= x <= a`|
|randint(N,N) | N | Returns a random integer in the specified interval `a <= x <= b`|
|sqrt(N) | N | Returns the Square Root of the Argument|
|cbrt(N) | N | Returns the Cube Root of the Argument|
|root(N, N) | N | Returns the Nth Root of the first Argument|
|exp(N) | N | Returns e to the power of the Argument (same as e()^N but shorter and faster this way)|
|ln(N) | N | Returns the logarithm to base e of the Argument|
|log2(N) | N | Returns the logarithm to base 2 of the Argument|
|log10(N) | N | Returns the logarithm to base 10 of the Argument|
|log(N,N) | N | Returns the logarithm to base Argument 2 of Argument 1|
|e() | N | Returns Euler's Constant|
|inf() | N | Returns the constant INF|
|pi() | N | Returns the constant PI|


###Triognomic Functions
| Usage | R | Description |
|---:|---|:---|
|toRad(N) | N | Converts Degree angles to Radian angles|
|toDeg(N) | N | Converts Radian angles to Degree angles|
|sin(N) | N | Returns the sine of N degrees |
|cos(N) | N | Returns the cosine of N degrees |
|tan(N) | N | Returns the tangent of N degrees |
|cot(N) | N | Returns the cotangent of N degrees |
|sec(N) | N | Returns the secant of N degrees |
|csc(N) | N | Returns the cosecant of N degrees |
|asin(N) | N | Returns the inverse sine of the argument, in degrees|
|acos(N) | N | Returns the inverse cosine of the argument, in degrees|
|atan(N) | N | Returns the inverse tangent of the argument, in degrees|
|atan(N,N) | N | Returns the inverse tangent of the arguments (arg1 / arg2), in degrees. This function accounts for positive/negative arguments, and arguments at or close to 0. Commonly known as atan2.|
|sinh(N) | N | Returns the hyperbolic sine of N|
|cosh(N) | N | Returns the hyperbolic cosine of N|
|tanh(N) | N | Returns the hyperbolic tangent of N|
|coth(N) | N | Returns the hyperbolic cotangent of N|
|sech(N) | N | Returns the hyperbolic secant of N |
|csch(N) | N | Returns the hyperbolic cosecant of N |

All of these functions work with degrees. Variants that work with radians exists with suffix `r` (`sinr`, `atanr`, etc)

##Converting to string
| Usage | R | Description |
|---:|---|:---|
|toString(N)| S | Converts the number to a string. This is done implicitly when adding to a string (`String=String+Number` works) |
|N:toString()| S | Identical to above |
|toString(N,N)| S | Converts the number to a string, using the specified base. `Hexadecimal_string=toString(Number, 16)` |
|N:toString(N)| S | Identical to above. `Hexadecimal_string=Number:toString(16)` |
