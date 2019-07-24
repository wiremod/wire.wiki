{{TOC limit|3}}
This wiki has been created so that everyone with a github account can contribute to the documentation, so please do.  If what you are looking for isn't listed here, use [https://www.reddit.com/r/wiremod the subreddit] or the [https://discord.gg/H8UKY3Y Discord server].
==Features==
===Syntax===
The syntax in the Expression 2 will take some time to get used to, but will give you a lot of power over your expressions. Remember there is not just one way to code something, you can accomplish the same task in several ways.

In Expression 2 conditionals, numbers are considered false if they equal 0. Otherwise, they are considered true.
Functions and methods which conceptually return "true" or "false" return 1 and 0 respectively.

{|style="background:#E6E6FA"
!align="left" width="200"| Syntax
!align="left" width="450"| Example
!align="left" width="1100"| Description
|-
| &#35; || &#35;This is a comment || Anything written after "&#35;" on the same line will be treated as a comment (it will be ignored when the chip runs)
|-
| &#35;[Comment]&#35; || &#35;[This is a multi-line<br/> comment]&#35; || Anything between &#35; brackets will be treated as a comment (it will be ignored when the chip runs) 
|-
| if () {} || if (A) {B = C} || If the value (the condition) between the parentheses is true, then run the statements between the braces.
|-
| else {} || else {A = B} || '''Must be preceded by if () {} or elseif () {}.''' If the previous condition was ''false'' then run the statements between the braces.
|-
| elseif () {} || elseif (A) {B = C} || '''Must be preceded by if () {} or elseif () {}.''' If the previous condition was false ''and'' the value between the parentheses is true, then run the statements between the braces.
|-

| ( ? : ) || D = A ? B : C || If A is true then return B otherwise return C. Note: <code>A ?: B</code> is the same as <code>A ? A : B</code>
|-
| & || if (A & B) {C = 1} || Returns 1 if both A and B are true.
|-
| <nowiki> |</nowiki> || if (A <nowiki>|</nowiki> B) {C = 1} || Returns 1 if A or B is true.
|-
|! || if (!A) {B = 1} || '''Must precede a value.''' Returns 1 if A is false (same as <code>A == 0</code>).
|-
| ~ || if (~Button & Button) {DO stuff} || '''Must precede an input variable.''' Returns 1 if the current execution was caused by a change in the input variable.
|-
| $ || Opitch = Pitch + $Pitch * 3 || '''Must precede an input/output/persistent variable which has a subtraction operator.''' Returns the current value of the variable minus the value of the variable at the end of the last execution. Note: Acceleration == $Velocity only when intervals are one second apart.
Can also be used to check if a variable has changed.
|-
| -> || ->Input or ->Output || If you use it on an input, it returns 1 if the input is wired to something. If you use it on an output, it returns the number of wires to the output.
|-
| &#35;ifdef || &#35;ifdef entity:setAlpha(number) || Checks if the given Function is usable on the Server.
|-
| &#35;else || &#35;else || '''Must be preceded by &#35;ifdef.''' If the given Function is NOT usable on the Server then run the Code after it.
|-
| &#35;endif || &#35;endif || '''Must be preceded by &#35;ifdef or &#35;else.''' Closes the &#35;ifdef Statement.
|-
| switch () {} || switch (A) {case B, print("A equals B") break case C, print("A equals C") break default, print("A is something else") break} || Runs the case that is equal to A, otherwise runs default.
|}

=====Variables=====

In Expression 2, all variables must start with a capital letter. For instance:

{|style="background:#E6E6FA"
!align="left" width="200"| Syntax
!align="left" width="1100"| Description
|-
| @persist variable || This will '''not''' work, as the "variable" does not begin with a capital letter.
|-
| @persist Variable || This, however, will work, as "Variable" begins with a capital letter.
|}

=====@trigger directive=====

The trigger directive can selectively enable or disable inputs from triggering executions.
Possible values are all/none, but also a list of inputs.

{|style="background:#E6E6FA"
!align="left" width="200"| Syntax
!align="left" width="1100"| Description
|-
| @trigger all || Default behavior, inputs always trigger executions
|-
| @trigger none  || Will never trigger from inputs, only timers, etc
|-
| @trigger Time Button || Will only trigger if the inputs Time or Button has changed
|}

=====@model directive=====

The model directive can be used to set the model of your expression chip.
@model *model path*

=====@autoupdate directive=====

Using the autoupdate directive will enable auto updating. What this means is that whenever you paste a duplication of an E2 with autoupdate enabled, the E2 will check your files for a new version of that E2 and upload it.
Note:
* Only works on saved E2s.
* To disable autoupdate, simply don't write @autoupdate
* If you for some reason need to get an old version of your E2 from a dupe, you will have to temporarily change the name of your E2 so that the autoupdate feature doesn't find the file. Then it'll silently fail and leave you with the old code.

===Loops===
E2 features three types of loop: while loops, for loops and foreach loops. These allow instructions to be repeated many times in one execution, rather than relying on multiple executions to perform repeat tasks. Be aware that loops that perform too many instructions during an execution will exceed the E2's op quota and cause it to stop running (see "Performance" below).

{|style="background:#E6E6FA"
!align="left" width="200"| Syntax
!align="left" width="450"| Example
!align="left" width="1100"| Description
|-
| while () {} || while (A) {B++} || Any instructions between the braces will repeat, as long as the condition between the parentheses is true. If the condition is false, the instructions will be skipped and the E2 will continue from the end of the loop. Note that the condition is only checked at the very start of each loop.
|-
| for () {} || for (I = A, B[, C]) {} || Adds a value C to a Variable over every iteration until it equals a value B.  If a step C is not specified it will be set to one. Note that A and B are evaluated only once - if they are calculated from variables that the loop sets to new values, this will not change the number of iterations.
|-
| foreach () {} || foreach(K,V:type=Table) {} || Loops over each element of the specified type in Table. Assigns the key to K and the value to V. Elements that are not of the specified types are skipped. Elements can be added, removed, or modified, however elements that are added will not be processed in the current loop. '''Will only loop through string indexes when using tables'''.
|-
| continue || if (A) {continue} || '''Can only be used within a while/for/foreach loop'''. This will immediately return to the start of the loop, skipping any following instructions.
|-
| break || if (A) {break} || '''Can only be used within a while/for/foreach loop'''. This will immediately go to the end of the loop and exit it, skipping any following instructions.
|}

===Performance===
Did some performance tests in Garry's Mod to see what it could churn out:

~3.000.000/s arithmetic operations (+-*/) on numbers, 2000 ops, 200 executions in 0.13s

~850.000/s arithmetic operations (+-*/) on vectors, 2000 ops, 100 executions in 0.23s

Although E2 can do a lot, it has quotas to prevent servers from lagging. If the amount of ops used in a tick exceeds the tickquota, then the expression shuts down. Every tick, the ops used minus the softquota is added to a counter, if that counter exceeds the hardquota, then the expression shuts down. If your expression is shutting down, then it is recommended you learn better coding practices, such as storing commonly used values in a variable.

===Editor Shortcut Keys===
{|style="background:#E6E6FA"
!align="left" width="150"| Shortcut
!align="left" width="250"| Description
|-
| Ctrl-Space || Validate (and move cursor to error)
|-
| Ctrl-S || Save
|-
| Ctrl-Q || Close
|-
| Ctrl-Z || Undo
|-
| Ctrl-Y || Redo
|-
| Ctrl-X || Cut
|-
| Ctrl-C || Copy
|-
| Ctrl-V || Paste
|-
| Ctrl-A || Select all
|-
| Ctrl-I / Tab || Indent
|-
| Ctrl-O / Shift-Tab || Outdent
|-
| Ctrl-K || Comment the selected block
|-
| Ctrl-Shift-K || Uncomment the selected block
|-
| Ctrl-F || Find
|-
| Ctrl-H || Replace
|-
| Ctrl-Up || Scroll up
|-
| Ctrl-Down || Scroll down
|-
| Ctrl-Left || Jump one word left
|-
| Ctrl-Right || Jump one word right
|-
| Ctrl-Home || Go to first line
|-
| Ctrl-End || Go to last line
|-
| Ctrl-D || Duplicate line
|}

==Tutorials==

If you make a guide related to E2, please feel free to add it to this list!

*[http://www.youtube.com/ElementWire ElementWire's YouTube channel]
*[http://www.youtube.com/UltimateWire UltimateWire's YouTube channel]
*[http://www.youtube.com/NickMBR NickMBR's YouTube channel PT-BR]
*[http://www.youtube.com/dvdvideo1234 DVD's YouTube channel]
*[https://docs.google.com/document/d/1MNKFwi8qnF4aPPiSTw0wYixiySx7x_rQcmDNyKGKhYg/pub Revan's Expression Gate 2 Guide - The Basics]
*[https://web.archive.org/web/20160301112345/http://www.wiremod.com/forum/expression-2-discussion-help/9766-intermediate-guide-expression-2-a.html In-depth guide by Matte]
*[https://web.archive.org/web/20160324212824/http://www.wiremod.com/forum/expression-2-discussion-help/32188-player-targeter-script.html Player Targeting E2 in detail]
*[https://www.maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index0548-2.html Expression 2 Guide]
*[https://www.maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index3edb.html Expression 2 Examples]
*[https://www.maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/indexe0aa-2.html E2 And Plugs with Buttons]

Don't see the tutorial you need here?
Check out the [https://web.archive.org/web/20160324213016/http://www.wiremod.com/forum/expression-2-discussion-help/22593-e2-all-about-tutorials-links-them-tips-making-them.html tutorial list] at the fourm archives.

Still can't find the tutorial you need?
Ask a question in [https://www.reddit.com/r/wiremod the subreddit] or the [https://discord.gg/cqJ45CT Discord server].

==Console Commands==
{|style="background:#E6E6FA"
!align="left" width="210"| Command
!align="left" width="*"| Description
|-
|wire_expression2_model &lt;model&gt; || Manually changes the expression's model.
|-
|wire_expression2_reload || Reloads all E2 extensions, useful for debugging your own extensions. Keep in mind that client-side files will be taken from gmod's cache in multi-player mode.
|-
|wire_expression2_debug 0/1 || Toggles debug mode, which shows info that might be useful for the developers. You need to do "wire_expression2_reload" after changing for this to have any effect.
|-
|wire_expression2_extension_enable &lt;extension&gt; || Enables the specified extension.
|-
|wire_expression2_extension_disable &lt;extension&gt; || Disables the specified extension.
|-
|wire_expression2_unlimited 0/1 || Enables/disables performance limiting.
|-
|}
Note: Most E2 addons do not register themselves as extensions and thus cannot be turned on or off with the above commands. A notable exception is the [[propcore]] extension in the UWSVN, which is disabled by default.

Also, you must run wire_expression2_reload in order for enabling/disabling extensions to take effect.

==Datatypes==
Expression2 uses several datatypes and to keep the wiki at a reasonable size we use a shorthand for those datatypes, here is a list of all the shorthands used and the datatype they represent.
{|style="background:#E6E6FA"
!align="left" width="*"| Shorthand
!align="left" width="150"| Datatype
|-
|[[Type-Number.png]] || [[#Number|Number]]
|-
|[[Type-Vector2.png]] / [[Type-Vector.png]] / [[Type-Vector4.png]] || [[#Vector|2D / 3D / 4D Vector]]
|-
|[[Type-Angle.png]] || [[#Angle|Angle]]
|-
|[[Type-String.png]] || [[#String|String]]
|-
|[[Type-Entity.png]] || [[#Entity|Entity]]
|-
|[[Type-Array.png]] || [[#Array|Array]]
|-
|[[Type-Table.png]] || [[#Table|Table]]
|-
|[[Type-RangerData.png]] || [[#Built-In_Ranger|Ranger Data]]
|-
|[[Type-Bone.png]] || [[#Bone|Bone]]
|-
|[[Type-Matrix2.png]] / [[Type-Matrix.png]] / [[Type-Matrix4.png]] || [[#Matrix|2x2 / 3x3 / 4x4 Matrix]]
|-
|[[Type-WireLink.png]] || [[#Wirelink|Wirelink]]
|-
|[[Type-ComplexNumber.png]] || [[#Complex|Complex number]]
|-
|[[Type-Quaternion.png]] || [[#Quaternion|Quaternion]]
|-
|}

===Number===
Numbers, lots of them...

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|N + N || [[Type-Number.png]] || Addition
|-
|N - N || [[Type-Number.png]] || Subtraction
|-
|N * N || [[Type-Number.png]] || Multiplication
|-
|N / N || [[Type-Number.png]] || Division
|-
|N ^ N || [[Type-Number.png]] || Exponentiation (N to the power of N)
|-
|N % N || [[Type-Number.png]] || Modulo, returns the Remainder after Argument 1 has been divided by Argument 2. Note "-1 % 3 = 2"
|-
|mod(N, N) || [[Type-Number.png]] || Modulo, returns the Remainder after Argument 1 has been divided by Argument 2. Note "mod(-1, 3) = -1"
|-
|sqrt(N) || [[Type-Number.png]] || Returns the Square Root of the Argument
|-
|cbrt(N) || [[Type-Number.png]] || Returns the Cube Root of the Argument
|-
|root(N, N) || [[Type-Number.png]] || Returns the Nth Root of the first Argument
|-
|e() || [[Type-Number.png]] || Returns Euler's Constant
|-
|exp(N) || [[Type-Number.png]] || Returns e to the power of the Argument (same as e()^N but shorter and faster this way)
|-
|ln(N) || [[Type-Number.png]] ||  Returns the logarithm to base e of the Argument
|-
|log2(N) || [[Type-Number.png]] || Returns the logarithm to base 2 of the Argument
|-
|log10(N) || [[Type-Number.png]] ||  Returns the logarithm to base 10 of the Argument
|-
|log(N,N) || [[Type-Number.png]] ||  Returns the logarithm to base Argument 2 of Argument 1
|-
|abs(N) || [[Type-Number.png]] || Returns the Magnitude of the Argument
|-
|ceil(N) || [[Type-Number.png]] || Rounds the Argument up to the nearest Integer
|-
|ceil(N,N) || [[Type-Number.png]] || Rounds Argument 1 up to Argument 2's decimal precision
|-
|floor(N) || [[Type-Number.png]] || Rounds the Argument down to the nearest Integer
|-
|floor(N,N) || [[Type-Number.png]] || Rounds Argument 1 down to Argument 2's decimal precision
|-
|round(N) || [[Type-Number.png]] || Rounds the Argument to the nearest Integer
|-
|round(N,N) || [[Type-Number.png]] ||  Rounds Argument 1 to Argument 2's decimal precision
|-
|int(N) || [[Type-Number.png]] || Returns the Integer part of the Argument (same as floor(N))
|-
|frac(N) || [[Type-Number.png]] || Returns the Fractional part of the Argument (same as N - floor(N))
|-
|clamp(N,N,N) || [[Type-Number.png]] || If Arg1 <= Arg2 (min) returns Arg2; If Arg1 >= Arg3 (max) returns Arg3; otherwise returns Arg1.
|-
|inrange(N,N<sub>2</sub>,N<sub>3</sub>) || [[Type-Number.png]] || Returns 1 if ''N'' is in the interval [''N<sub>2</sub>''; ''N<sub>3</sub>''], 0 otherwise. This means it is equivalent to ((''N<sub>2</sub>'' <= ''N'') & (''N'' <= ''N<sub>3</sub>''))
|-
|sign(N) || [[Type-Number.png]] || Returns the sign of argument (-1,0,1) [''sign(N) = N / abs(N)'' ]
|-
|min(N,N) || [[Type-Number.png]] || Returns the lowest value Argument
|-
|min(N,N,N) || [[Type-Number.png]] || Returns the lowest value Argument
|-
|min(N,N,N,N) || [[Type-Number.png]] || Returns the lowest value Argument
|-
|max(N,N) || [[Type-Number.png]] || Returns the highest value Argument
|-
|max(N,N,N) || [[Type-Number.png]] || Returns the highest value Argument
|-
|max(N,N,N,N) || [[Type-Number.png]] || Returns the highest value Argument
|-
|random() || [[Type-Number.png]] || Returns a random floating-point number between 0 and 1 [''0 <= x < 1 '']
|-
|random(N) || [[Type-Number.png]] || Returns a random floating-point number between 0 and the specified value [''0 <= x < a '']
|-
|random(N,N) || [[Type-Number.png]] || Returns a random floating-point number between the specified interval [''a <= x < b '']
|-
|randint(N) || [[Type-Number.png]] || Returns a random integer from 1 to the specified value [''1 <= x <= a'' ]
|-
|randint(N,N) || [[Type-Number.png]] || Returns a random integer in the specified interval [''a <= x <= b '']
|-
|pi() || [[Type-Number.png]] || Returns the constant PI
|-
|toRad(N) || [[Type-Number.png]] || Converts Degree angles to Radian angles
|-
|toDeg(N) || [[Type-Number.png]] || Converts Radian angles to Degree angles
|-
|sin(N) || [[Type-Number.png]] || Returns the sine of N degrees 
|-
|cos(N) || [[Type-Number.png]] || Returns the cosine of N degrees 
|-
|tan(N) || [[Type-Number.png]] || Returns the tangent of N degrees 
|-
|cot(N) || [[Type-Number.png]] || Returns the cotangent of N degrees 
|-
|sec(N) || [[Type-Number.png]] || Returns the secant of N degrees 
|-
|csc(N) || [[Type-Number.png]] || Returns the cosecant of N degrees 
|-
|asin(N) || [[Type-Number.png]] || Returns the inverse sine of the argument, in degrees
|-
|acos(N) || [[Type-Number.png]] || Returns the inverse cosine of the argument, in degrees
|-
|atan(N) || [[Type-Number.png]] || Returns the inverse tangent of the argument, in degrees
|-
|atan(N,N) || [[Type-Number.png]] || Returns the inverse tangent of the arguments (arg1 / arg2), in degrees. This function accounts for positive/negative arguments, and arguments at or close to 0. Commonly known as atan2.
|-
|sinh(N) || [[Type-Number.png]] || Returns the hyperbolic sine of N
|-
|cosh(N) || [[Type-Number.png]] || Returns the hyperbolic cosine of N
|-
|tanh(N) || [[Type-Number.png]] || Returns the hyperbolic tangent of N
|-
|coth(N) || [[Type-Number.png]] || Returns the hyperbolic cotangent of N
|-
|sech(N) || [[Type-Number.png]] || Returns the hyperbolic secant of N 
|-
|csch(N) || [[Type-Number.png]] || Returns the hyperbolic cosecant of N 
|-
|sinr(N) || [[Type-Number.png]] || Returns the sine of N radians 
|-
|cosr(N) || [[Type-Number.png]] || Returns the cosine of N radians 
|-
|tanr(N) || [[Type-Number.png]] || Returns the tangent of N radians 
|-
|cotr(N) || [[Type-Number.png]] || Returns the cotangent of N radians
|-
|secr(N) || [[Type-Number.png]] || Returns the secant of N radians 
|-
|cscr(N) || [[Type-Number.png]] || Returns the cosecant of N radians
|-
|asinr(N) || [[Type-Number.png]] || Returns the inverse sine of the argument, in radians
|-
|acosr(N) || [[Type-Number.png]] || Returns the inverse cosine of the argument, in radians
|-
|atanr(N) || [[Type-Number.png]] || Returns the inverse tangent of the argument, in radians
|-
|atanr(N,N) || [[Type-Number.png]] || Returns the inverse tangent of the arguments (arg1 / arg2), in radians. This function accounts for positive/negative arguments, and arguments at or close to 0. Commonly known as atan2.
|-
|A = B || [[Type-Number.png]] || Assignment (set A equal to B)
|-
|A++ || [[Type-Number.png]] || Assignment adding 1 (increases A by 1, same as "A += 1")
|-
|A--  || [[Type-Number.png]] || Assignment subtracting 1 (decreases A by 1, same as "A -= 1")
|-
|A += B || [[Type-Number.png]] || Assignment using addition (increases A by B, same as "A = (A + B)")
|-
|A -= B || [[Type-Number.png]] || Assignment using subtraction (decreases A by B, same as "A = (A - B)")
|-
|A /= B || [[Type-Number.png]] || Assignment using division 
|-
|A %= B || [[Type-Number.png]] || Assignment using modulo
|-
|A ^= B || [[Type-Number.png]] || Assignment using exponentiation  
|-
|A == B || [[Type-Number.png]] || Returns 1 if A is equal to B
|-
|A != B || [[Type-Number.png]] || Returns 1 if A is not equal to B
|-
|A > B || [[Type-Number.png]] || Returns 1 if A is greater than B
|-
|A < B || [[Type-Number.png]] || Returns 1 if A is less than B
|-
|A >= B || [[Type-Number.png]] || Returns 1 if A is greater or equal to B
|-
|A <= B || [[Type-Number.png]] || Returns 1 if A is less than or equal to B
|-
|}

===String===

String support allows you to manipulate text with E2. Text screens now have an input for strings.

Create a string by wrapping the text in quotation marks, for example; "text goes here". Equal (==) and Not equal (!=) operators are available, as is concatenation (+), for joining strings and numbers in any order. Concatenation returns a string. The first character of a string has the index 1. Negative indices are counted from the end of the string, with the last character being -1. Positive indices will be capped to the string's length.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|S[N] || [[Type-String.png]] || Returns Nth letter of the string, formatted as a string. Read-only.
|-
|S:index(N) || [[Type-String.png]] || Returns Nth letter of the string, formatted as a string.
|-
|S:length() || [[Type-Number.png]] || Returns the length of the string.
|-
|S:upper() || [[Type-String.png]] || All characters are made uppercase
|-
|S:lower() || [[Type-String.png]] || All characters are made lowercase
|-
|S:sub(N) || [[Type-String.png]] || Returns a substring, starting at the number argument and ending at the end of the string
|-
|S:sub(N,N) || [[Type-String.png]] || Returns a substring, starting at the first number argument and ending at the second
|-
|S:left(N) || [[Type-String.png]] || Returns N amount of characters starting from the leftmost character
|-
|S:right(N) || [[Type-String.png]] || Returns N amount of characters starting from the rightmost character
|-
|S:find(S) || [[Type-Number.png]] || Returns the 1st occurrence of the string S, returns 0 if not found
|-
|S:find(S, N) || [[Type-Number.png]] || Returns the 1st occurrence of the string S starting at N and going to the end of the string, returns 0 if not found
|-
|S:findRE(S2) || [[Type-Number.png]] || Works like find, but allows usage of [https://www.lua.org/manual/5.3/manual.html#6.4.1 lua patterns]
|-
|S:findRE(S2, N) || [[Type-Number.png]] || Works like find, but allows usage of  [https://www.lua.org/manual/5.3/manual.html#6.4.1 lua patterns]
|-
|S:explode(S) || [[Type-Array.png]] || Splits the string into an array, along the boundaries formed by the string S. See also [https://wiki.garrysmod.com/page/string/Explode string.Explode]
|-
|S:repeat(N) || [[Type-String.png]] || Repeats the input string N times
|-
|S:trim() || [[Type-String.png]] || Trims away spaces at the beginning and end of a string
|-
|S:trimLeft() || [[Type-String.png]] || Trims away opening spaces on the string
|-
|S:trimRight() || [[Type-String.png]] || Trims away spaces at the end of a string
|-
|S:replace(S,S) || [[Type-String.png]] || Finds and replaces every occurrence of the first argument with the second argument
|-
|S:replaceRE(S2,S3) || [[Type-String.png]] || Runs [http://wiki.garrysmod.com/page/string/gsub string.gsub](''S'', ''S2'', ''S3'') and returns the result.
|-
|S:reverse() || [[Type-String.png]] || Returns a reversed version of ''S''
|-
|S:toNumber() || [[Type-Number.png]] || Parses a number from a string.
|-
|S:toNumber(N) || [[Type-Number.png]] || Parses a number from a string. The argument given is the base. I.e. toNumber(16) will parse hex.
|-
|toString(N) || [[Type-String.png]] || Formats a number as a string. (Numbers may be concatenated into a string without using this function)
|-
|N:toString() || [[Type-String.png]] || Formats a number as a string. (Numbers may be concatenated into a string without using this function)
|-
|toString(N,N) || [[Type-String.png]] || Formats a number as a string, using argument 2 as the base. i.e. using 16 for base would convert the number to hex.
|-
|N:toString(N) || [[Type-String.png]] || Formats a number as a string, using argument 2 as the base. i.e. using 16 for base would convert the number to hex.
|-
|toChar(N) || [[Type-String.png]] || Returns a one-character string from its [http://en.wikipedia.org/wiki/ASCII ASCII code], where 32 = argument 1 = 255. An empty string is returned for numbers outside that range.
|-
|toByte(S) || [[Type-Number.png]] || Returns the ASCII code of the 1st character in the string
|-
|toByte(S,N) || [[Type-Number.png]] || Returns the ASCII code of the Nth character in the string
|-
|format(S,...) || [[Type-String.png]] || Formats a values exactly like Lua's [http://www.lua.org/manual/5.1/manual.html#pdf-string.format string.format]. Any number and type of parameter can be passed through the "...". Prints errors to the chat area.
|-
|S:match(S2) || [[Type-Array.png]] || runs [http://wiki.garrysmod.com/page/string/match string.match](''S'', ''S2'') and returns the sub-captures as an array.
|-
|S:match(S2,N) || [[Type-Array.png]] || runs [http://wiki.garrysmod.com/page/string/match string.match](''S'', ''S2'', ''N'') and returns the sub-captures as an array.
|-
|S:matchFirst(S2) || [[Type-String.png]] || runs [http://wiki.garrysmod.com/page/string/match string.match](''S'', ''S2'') and returns the first match or an empty string if the match failed.
|-
|S:matchFirst(S2,N) || [[Type-String.png]] || runs [http://wiki.garrysmod.com/page/string/match string.match](''S'', ''S2'', ''N'') and returns the first match or an empty string if the match failed.
|}

===Entity===
These entity functions allow you to get information from, and directly manipulate, entities in the game world (such as props). Entities can be found using many methods, from target finders, entity markers and even the expression itself with entity() from selfaware.

Since the expression collects the data directly from the entity, it is much faster to handle calculations from within the E2 than having a beacon-sensor send its information to the gate.

A valid entity will return true in an if-statement. This is helpful for preventing LUA errors resulting from using entity commands on entities which have been destroyed.

The only operators available for entities are equal and not equal. In addition, if(Entity) will return true only if there is a valid entity.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|entity(N) || [[Type-Entity.png]] || Gets the entity associated with the ID. If no ID is specified, this gets the entity of the expression chip in which this line is written.
|-
|owner() || [[Type-Entity.png]] || Gets the owner of the expression ( same as entity():owner() )
|-
|E:id() || [[Type-Number.png]] || Gets the numeric id of an entity
|-
|noentity() || [[Type-Entity.png]] || Returns an invalid entity
|-
|E[S,&lt;type&gt;]=X || &nbsp; || Saves the value to the entity with the specified index string
|-
|E[S,type]=X || &lt;type&gt; || Retrieves the requested data from the string
|-
|E:type() || [[Type-String.png]] || Gets the class of an entity
|-
|E:model() || [[Type-String.png]] || Gets the model of an entity
|-
|E:owner() || [[Type-Entity.png]] || Gets the owner of an entity
|-
|E:name() || [[Type-String.png]] || Gets the name of a player 
|-
|E:steamID() || [[Type-String.png]] || Gets the steam ID of the player
|-
|E:isSteamFriend(E) || [[Type-Number.png]] || Returns if the given Entity is a steam friend of the first Entity
|-
|E:steamFriends() || [[Type-Array.png]] || Returns an array with E's steam friends on the server E is playing on
|-
|players() || [[Type-Array.png]] || Returns an array containing all players on the server
|-
|playersAdmins() || [[Type-Array.png]] || Returns an array containing all admins on the server
|-
|playersSuperAdmins()  || [[Type-Array.png]] || Returns an array containing all super admins on the server
|-
|E:pos() || [[Type-Vector.png]] || Gets the position of the entity
|-
|E:eye() || [[Type-Vector.png]] || Gets a players view direction else entity forward direction
|-
|E:eyeAngles() || [[Type-Angle.png]] || Gets a players view direction
|-
|E:eyeTrace() || [[Type-RangerData.png]] || Performs a quick trace from the player's eye. Equivalent to rangerOffset(16384, E:shootPos(), E:eye()), but faster. Does not respect filters or ranger flags.
|-
|E:shootPos() || [[Type-Vector.png]] || Returns a players shoot position
|-
|E:aimEntity() || [[Type-Entity.png]] || Returns the entity that the entity is aiming at
|-
|E:aimBone() || [[Type-Bone.png]] || Returns the bone the player is currently aiming at
|-
|E:aimPos() || [[Type-Vector.png]] || Returns the point that the entity is looking at
|-
|E:aimNormal() || [[Type-Vector.png]] || Returns a normalized directional vector perpendicular to the surface pointed at
|-
|E:frags() || [[Type-Number.png]] || Returns the number of kills the player has made
|-
|E:deaths() || [[Type-Number.png]] || Returns the number of times the player died
|-
|E:team() || [[Type-Number.png]] || Returns the team number a player is on
|-
|N:teamName() || [[Type-String.png]] || Returns the name of the team associated with the team number
|-
|teamColor(N) || [[Type-Vector.png]] || Returns the color of the team associated with the team number
|-
|E:forward() || [[Type-Vector.png]] || Gets the forward direction of the entity <sup>2)</sup>
|-
|E:right() || [[Type-Vector.png]] || Gets the right direction of the entity
|-
|E:up() || [[Type-Vector.png]] || Gets the up direction of the entity
|-
|E:vel() || [[Type-Vector.png]] || Gets the velocity of the entity
|-
|E:velL() || [[Type-Vector.png]] || Gets the local velocity of the entity
|-
|E:boxCenter() || [[Type-Vector.png]] || Gets the center of the entity's bounding box, as a local position vector
|-
|E:boxCenterW() || [[Type-Vector.png]] || Same as E:toWorld(E:boxCenter()), but is slightly faster because Lua does the toWorld for you (This convenience function was added because you tend to use toWorld(boxCenter()) a lot when using applyForce & co.)
|-
|E:boxMax() || [[Type-Vector.png]] || Gets the maximum local XYZ of the entity's bounding box (the "highest" corner), as a local position vector
|-
|E:boxMin() || [[Type-Vector.png]] || Gets the minimum local XYZ of the entity's bounding box (the "lowest" corner), as a local position vector
|-
|E:boxSize() || [[Type-Vector.png]] || Gets the dimensions of the entity's bounding box as a vector (length, width, height)
|- 
|E:nearestPoint(V) || [[Type-Vector.png]] || Returns the closest point on the edge of the entity's bounding box to the given vector.
|-
|E:aabbMax() || [[Type-Vector.png]] || Gets the maxmimum local position of the entity's axis aligned bounding box.
|-
|E:aabbMin() || [[Type-Vector.png]] || Gets the minimum local position of the entity's axis aligned bounding box.
|-
|E:aabbSize() || [[Type-Vector.png]] || Gets the size of the entity's axis aligned bounding box.
|-
|E:toWorld(V) || [[Type-Vector.png]] || Transforms from a vector local to ''E'' to a world vector.
|-
|E:toLocal(V) || [[Type-Vector.png]] || Transforms from a world vector to a vector local to ''E''.
|-
|E:toWorld(A) || [[Type-Angle.png]] || Transforms from an angle local to ''E'' to a world angle.
|-
|E:toLocal(A) || [[Type-Angle.png]] || Transforms from a world angle to an angle local to ''E''.
|-
|E:toWorldAxis(V) || [[Type-Vector.png]] || Transforms an axis local to ''E'' to a global axis.
|-
|E:toLocalAxis(V) || [[Type-Vector.png]] || Transforms a world axis to an axis local to ''E''.
|-
|E:angVel() || [[Type-Angle.png]] || Gets the angular velocity of the entity
|-
|E:angVelVector() || [[Type-Vector.png]] || Returns local rotation axis, velocity and direction given as the vector's direction, magnitude and sense
|-
|E:angles() || [[Type-Angle.png]] || Gets the pitch, yaw and roll of the entity
|-
|E:radius() || [[Type-Number.png]] || Gets the size of the object (not precisely, but useful)
|-
|E:height() || [[Type-Number.png]] || Gets the height of a player or npc
|-
|E:bearing(V) || [[Type-Number.png]] || Gets the bearing from the entity to the vector
|-
|E:elevation(V) || [[Type-Number.png]] || Gets the elevation from the entity to the vector
|-
|E:heading(V) || [[Type-Angle.png]] || Gets the elevation and bearing from the entity to the vector
|-
|E:health() || [[Type-Number.png]] || Gets the health of the entity
|-
|E:armor() || [[Type-Number.png]] || Gets the armor of the player
|-
|E:volume() || [[Type-Number.png]] || Gets the volume of the entity
|-
|E:mass() || [[Type-Number.png]] || Gets the mass of the entity
|-
|E:timeConnected() || [[Type-Number.png]] || Returns a players time connected to a server
|-
|E:creationTime() || [[Type-Number.png]] || Returns the time the entity was created on, relative to curtime
|-
|E:massCenter() || [[Type-Vector.png]] || Gets the Center of Mass of the entity
|-
|E:massCenterL() || [[Type-Vector.png]] || Gets the center of mass as a local vector
|-
|E:setMass(N) || &nbsp; || Sets the mass of the entity (between 0.001 and 50,000)
|-
|E:inertia() || [[Type-Vector.png]] || Gets the principal components of the entity's inertia tensor in the form ( I<sub>xx</sub>, I<sub>yy</sub>, I<sub>zz</sub> )
|-
|E:elasticity() || [[Type-Number.png]] || Gets the elasticity (bounciness) of the entity
|-
|E:friction() || [[Type-Number.png]] || Gets the friction of the entity
|-
|E:applyForce(V) || &nbsp; || Applies force to the entity according to the given vector's direction and magnitude
|-
|E:applyOffsetForce(V,V) || &nbsp; || Applies force to the entity according to the first vector from the location of the second
|-
|E:applyAngForce(A) || &nbsp; || Applies torque to the entity according to the given local angle
|-
|E:applyTorque(V) || &nbsp; || Applies torque according to the given local vector, representing the torque axis, magnitude and direction
|-
|E:isPlayer() || [[Type-Number.png]] || Is the entity a player?
|-
|E:inGodMode() || [[Type-Number.png]] || Is the player in god mode?
|-
|E:isOnFire() || [[Type-Number.png]] || Is the entity on fire?
|-
|E:isWeapon() || [[Type-Number.png]] || Is the entity a weapon?
|-
|E:isNPC() || [[Type-Number.png]] || Is the entity a NPC?
|-
|E:isFrozen() || [[Type-Number.png]] || Is the entity frozen?
|-
|E:isVehicle() || [[Type-Number.png]] || Is the entity a vehicle?
|-
|E:inVehicle() || [[Type-Number.png]] || Is the player in a vehicle?
|-
|E:isWorld() || [[Type-Number.png]] || Is the entity the world?
|-
|E:isOnGround() || [[Type-Number.png]] || Is the player/NPC resting on something?
|-
|E:isUnderWater() || [[Type-Number.png]] || Is the entity under water?
|-
|E:isPlayerHolding() || [[Type-Number.png]] || Is the entity being held by a player?
|-
|E:isAdmin() || [[Type-Number.png]] || Is the player an admin?
|-
|E:isSuperAdmin() || [[Type-Number.png]] || Is the player a super admin?
|-
|E:isAlive() || [[Type-Number.png]] || Is the player or NPC alive?
|-
|E:isCrouch() || [[Type-Number.png]] || Is the player crouching?
|-
|E:inNoclip() || [[Type-Number.png]] || Is the player in noclip mode?
|-
|E:friends() || [[Type-Array.png]] || Returns an array of players on the prop protection friends list. 
|-
|E:trusts(E2) || [[Type-Number.png]] || Is E2 on the prop protection friends list of E?
|-
|E:keyAttack1() || [[Type-Number.png]] || Is the player pressing their primary fire key?
|-
|E:keyAttack2() || [[Type-Number.png]] || Is the player pressing their secondary fire key?
|-
|E:keyUse() || [[Type-Number.png]] || Is the player pressing their use key?
|-
|E:keyReload() || [[Type-Number.png]] || Is the player pressing their reload key?
|-
|E:keyZoom() || [[Type-Number.png]] || Is the player pressing their zoom key?
|-
|E:keyWalk() || [[Type-Number.png]] || Is the player pressing their walk key?
|-
|E:keySprint() || [[Type-Number.png]] || Is the player pressing their sprint key?
|-
|E:keyDuck() || [[Type-Number.png]] || Is the player pressing their duck key?
|-
|E:keyTurnLeft() || [[Type-Number.png]] || Is the player pressing their turn left key?
|-
|E:keyTurnRight() || [[Type-Number.png]] || Is the player pressing their turn right key?
|-
|E:keyPressed( S ) || [[Type-Number.png]] || Is the player pressing the specified key? List of keys here: http://wiki.garrysmod.com/page/Enums/KEY There is also the mouse keys ("mouse_left", "mouse_right", "mouse_middle", "mouse_4", "mouse_5", "mouse_wheel_up", and "mouse_wheel_down".) You don't need to write "KEY_", and they're case insensitive.
|-
|E:isTyping() || [[Type-Number.png]] || Is the player typing a message in chat?
|-
|E:driver() || [[Type-Entity.png]] || Returns the driver of the vehicle if there is one, nil otherwise
|-
|E:passenger() || [[Type-Entity.png]] || Returns the passenger of the vehicle if there is one, in single seat pods this will return the driver.
|-
|E:vehicle() || [[Type-Entity.png]] || Returns the entity of the vehicle that the specified player is in
|-
|E:lockPod(N)  || &nbsp; || 1 locks and 0 unlocks vehicle
|-
|E:ejectPod() || &nbsp; || Ejects player in vehicle
|-
|E:killPod() || &nbsp; || Kills player in vehicle
|-
|E:weapon() || [[Type-Entity.png]] || Returns the weapon that player E is currently holding
|-
|E:clip1() || [[Type-Number.png]] || Returns the amount of ammo in the primary clip of weapon E, -1 if there is no primary clip
|-
|E:clip2() || [[Type-Number.png]] || Returns the amount of ammo in the secondary clip of weapon E, -1 if there is no secondary clip <sup>1)</sup>
|-
|E:primaryAmmoType() || [[Type-String.png]] || Returns the type of primary ammo of weapon E as a number in a string
|-
|E:secondaryAmmoType() || [[Type-String.png]] || Returns the type of secondary ammo of weapon E as number in a string
|-
|E:ammoCount(S) || [[Type-Number.png]] || Returns the amount of stored ammo of type S on player E, excluding current clip
|-
|E:tool() || [[Type-String.png]] || returns the name of the tool the player E is currently holding
|-
|E:removeTrails() || &nbsp; || Removes the trail from ''E''
|-
|E:setTrails(N,N,N,S,V,N) || &nbsp; || StartSize, EndSize, Length, Material, Color (RGB), Alpha<br />Adds a trail to ''E'' with the specified attributes.
|-
|E:setTrails(N,N,N,S,V,N,N,N) || &nbsp; || StartSize, EndSize, Length, Material, Color (RGB), Alpha, AttachmentID, Additive<br />Adds a trail to ''E'' with the specified attributes.
|-
|E:lookupAttachment(string attachmentName) || [[Type-Number.png]] || Returns ''E'''s attachment ID associated with ''attachmentName''
|-
|E:attachmentPos(attachmentID) || [[Type-Vector.png]] || Returns ''E'''s attachment position associated with ''attachmentID''
|-
|E:attachmentAng(attachmentID) || [[Type-Angle.png]] || Returns ''E'''s attachment angle associated with ''attachmentID''
|-
|E:attachmentPos(string attachmentName) || [[Type-Vector.png]] || Same as ''E'':attachmentPos(''E'':lookupAttachment(''attachmentName''))
|-
|E:attachmentAng(string attachmentName) || [[Type-Angle.png]] || Same as ''E'':attachmentAng(''E'':lookupAttachment(''attachmentName''))
|}
:<sup>1)</sup> This is not the stored amount, no known weapon has a secondary clip, the AR2 and smg only have a storage, not a clip
:<sup>2)</sup> For <b>most</b> valid entities, E:
<div style="margin-left:15%;"><lua>E:toLocal(E:pos()+E:forward()) == vec(1, 0, 0)
E:toLocal(E:pos()+E:right())   == vec(0,-1, 0)
E:toLocal(E:pos()+E:up())      == vec(0, 0, 1)</lua></div>
:Some entities (vehicles for instance) have differing axes.

Attachment documentation at the [https://web.archive.org/web/20160523170835/http://www.wiremod.com/forum/expression-2-discussion-help/14813-e2-entity-attachment-documentation.html forum archives]

===Vector===
Vectors are now properly implemented in the Expression 2, which means that they are as easy to work with as numbers. For those that know what vectors are, and how to use them, this is a great tool for creating many things.

2D and 4D vectors are also supported by E2. These include all the standard functions of 3D vectors listed here. If you're doing 2D vector operations, you can now do things much more efficiently. 4D vectors work in conjunction with matrices, and can be used as homogeneous representations of 3D vectors.

Operational functions can be used between numbers and vectors, e.g. N*V. Note that operations cannot be performed between two vectors of different size, for example multiplication between a 2D and a 3D vector. Though, you can still use operators on vectors of the same size. For example, subtracting <code>vec(1,2,3)</code> from <code>vec(4,3,2)</code> equals <code>vec(3,1,-1)</code>.
====2D Vector Commands====
Functions specific to 2D vectors
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|vec2(N,N) || [[Type-Vector2.png]] || Makes a 2D vector
|-
|vec2() || [[Type-Vector2.png]] || Same as vec2(0,0)
|-
|vec2(V) || [[Type-Vector2.png]] || Converts a 3D vector into a 2D vector (the z component is dropped)
|-
|vec2(V4) || [[Type-Vector2.png]] || Converts a 4D vector into a 2D vector (the z and w components are dropped)
|-
|V2:cross(V2)	 || [[Type-Number.png]] || Gets the 2D vector cross product/wedge product
|-
|shift(V2) || [[Type-Vector2.png]] || Swaps the vector's x,y components 
|-
|V2:rotate(N)	 || [[Type-Vector2.png]] || Rotates a vector by the argument (given in degrees)
|-
|V2:toAngle() || [[Type-Number.png]] || Returns the 2D angle of the vector (given in degrees, -180 to 180)
|-
|V:dehomogenized() || [[Type-Vector2.png]] || Converts a 2D homogeneous vector (x,y,w) into a 2D cartesian vector
|-
|bezier(V2,V2,V2,N) || [[Type-Vector2.png]] || Returns the 2D position on the bezier curve between the starting and ending 2D vector, given by the ratio (value between 0 and 1)
|-
|}

====3D Vector Commands====
Functions specific to 3D vectors
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|vec(N,N,N) || [[Type-Vector.png]] || Makes a 3D vector
|-
|vec() || [[Type-Vector.png]] || Same as vec(0,0,0)
|-
|vec(V2) || [[Type-Vector.png]] || Converts a 2D vector into a 3D vector (the z component is set to 0)
|-
|vec(V2,N) || [[Type-Vector.png]] || Converts a 2D vector into a 3D vector (the z component is set to the second argument)
|-
|vec(V4) || [[Type-Vector.png]] || Converts a 4D vector into a 3D vector (the w component is dropped)
|-
|vec(A) || [[Type-Vector.png]] || Changes an angle variable into a vector variable
|-
|randvec() || [[Type-Vector.png]] || Returns a uniformly distributed, random, normalized direction vector.
|-
|randvec(N<sub>1</sub>,N<sub>2</sub>) || [[Type-Vector.png]] || Returns a random vector with its components between ''N<sub>1</sub>'' and ''N<sub>2</sub>''
|-
|randvec(V<sub>1</sub>,V<sub>2</sub>) || [[Type-Vector.png]] || Returns a random vector between ''V<sub>1</sub>'' and ''V<sub>2</sub>''
|-
|V:cross(V)	 || [[Type-Vector.png]] || Gets the 3D vector cross product
|-
|shiftL(V) || [[Type-Vector.png]] || Shifts the vector's components left:  shiftL( x,y,z ) = ( y,z,x )
|-
|shiftR(V) || [[Type-Vector.png]] || Shifts the vector's components right:  shiftR( x,y,z ) = ( z,x,y )
|-
|V:rotate(A) || [[Type-Vector.png]] || Gets the rotated vector
|-
|V:rotate(N,N,N) || [[Type-Vector.png]] || Gets the rotated vector
|-
|V:toAngle() || [[Type-Angle.png]] || Gets the angles of the vector
|-
|V4:dehomogenized() || [[Type-Vector.png]] || Converts a 3D homogeneous vector (x,y,z,w) into a 3D cartesian vector
|-
|bezier(V,V,V,N) || [[Type-Vector.png]] || Returns the 3D position on the bezier curve between the starting and ending 3D vector, given by the ratio (value between 0 and 1)
|-
|pointHasContent( V, S ) || [[Type-Number.png]] || 'S' can be a string containing the last half of the CONTENTS_ enums (ie without the "CONTENTS_"). Multiple CONTENTS types can be seperated by a comma. Check: [http://wiki.garrysmod.com/page/Enums/CONTENTS] for a full list. Examples: "water,solid" or "empty,transparent". The function returns 1 if any one of the types are found in the vector point.
|-
|pointContents( V ) || [[Type-String.png]] || Returns a string with all the "content" types in the vector point, seperated by commas.
|-
|V:isInWorld() || [[Type-Number.png]] || Returns 1 if the position vector is within the world, 0 if not
|-
|  &nbsp; || &nbsp; || These six toWorld and toLocal functions work like GLua's [http://wiki.garrysmod.com/page/Entity/LocalToWorld Entity.LocalToWorld] and [http://wiki.garrysmod.com/page/Entity/WorldToLocal Entity.WorldToLocal], but return different things.
|-
|toWorld(V,A,V,A) || [[Type-Vector.png]] || Returns the new position.
|-
|toWorldAng(V,A,V,A) || [[Type-Angle.png]] || Returns the new angle.
|-
|toWorldPosAng(V,A,V,A) || [[Type-Array.png]] || Returns an array where the first index is the new position and the second index is the new angle.
|-
|-
|toLocal(V,A,V,A) || [[Type-Vector.png]] || Returns the new position.
|-
|toLocalAng(V,A,V,A) || [[Type-Angle.png]] || Returns the new angle.
|-
|toLocalPosAng(V,A,V,A) || [[Type-Array.png]] || Returns an array where the first index is the new position and the second index is the new angle.
|-
| &nbsp; || &nbsp;|| These functions work like e:bearing(v), e:elevation(v), but don't require an entity.
|-
|bearing(V,A,V) || [[Type-Number.png]] || Gets the bearing from the first position, at the specified angle, to the second position.
|-
|elevation(V,A,V) || [[Type-Number.png]] || Gets the elevation from the first position, at the specified angle, to the second position.
|-
|heading(V,A,V) || [[Type-Angle.png]] || Gets the bearing and elevation from the first position, at the specified angle, to the second position.
|-
|}

====4D Vector Commands====
Functions specific to 4D vectors. From a mathematics standpoint these are treated as 4D Cartesian vectors, where the 4th component is referred to as "w".
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|vec4(N,N,N,N) || [[Type-Vector4.png]] || Makes a 4D vector
|-
|vec4() || [[Type-Vector4.png]] || Same as vec4(0,0,0,0)
|-
|vec4(V2) || [[Type-Vector4.png]] || Converts a 2D vector into a 4D vector (the z and w components are set to 0)
|-
|vec4(V2,N,N) || [[Type-Vector4.png]] || Converts a 2D vector into a 4D vector (the z and w components are set to the second and third arguments)
|-
|vec4(V2,V2) || [[Type-Vector4.png]] || Creates a 4D vector from two 2D vectors
|-
|vec4(V) || [[Type-Vector4.png]] || Converts a 3D vector into a 4D vector (the w component is set to 0)
|-
|vec4(V,N) || [[Type-Vector4.png]] || Converts a 3D vector into a 4D vector (the w component is set to the second argument)
|-
|shiftL(V4) || [[Type-Vector4.png]] || Shifts the vector's components left:  shiftL( x,y,z,w ) = ( y,z,w,x )
|-
|shiftR(V4) || [[Type-Vector4.png]] || Shifts the vector's components right:  shiftR( x,y,z,w ) = ( w,x,y,z )
|-
|}

====Common Vector Commands====
Functions that apply to 2D and 3D vectors. They are written here in terms of 3D vectors, but apply to 2D and 4D vectors in the same way, also returning 2D or 4D vectors where applicable.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|ceil(V) || [[Type-Vector.png]] || Rounds XYZ up to the nearest integer
|-
|ceil(V,N) || [[Type-Vector.png]] || Rounds XYZ up to argument 2's decimal precision
|-
|floor(V) || [[Type-Vector.png]] || Rounds XYZ down to the nearest integer
|-
|floor(V,N) || [[Type-Vector.png]] || Rounds XYZ down to argument 2's decimal precision
|-
|round(V) || [[Type-Vector.png]] || Rounds XYZ to the nearest integer
|-
|round(V,N) || [[Type-Vector.png]] || Rounds XYZ to argument 2's decimal precision
|-
|mod(V,N) || [[Type-Vector.png]] || Returns the remainder after XYZ have been divided by argument 2
|-
|mod(V,V) || [[Type-Vector.png]] || Returns the remainder after the components of vector 1 have been divided by the components of vector 2
|-
|clamp(V,V,V) || [[Type-Vector.png]] || Clamps vector 1's XYZ between the XYZ of vector 2(min) and vector 3(max)
|-
|clamp(V,N,N) || [[Type-Vector.png]] || Returns a vector in the same direction as vector 1, with length clamped between argument 2(min) and argument 3(max)
|-
|min(V,V) || [[Type-Vector.png]] || Returns the vector with the smallest length
|-
|max(V,V) || [[Type-Vector.png]] || Returns the vector with the greatest length
|-
|minVec(V,V) || [[Type-Vector.png]] || Returns a vector combining the lowest value components of V1 and V2
|-
|maxVec(V,V) || [[Type-Vector.png]] || Returns the vector combining the highest value components of V1 and V2
|-
|mix(V,V,N) || [[Type-Vector.png]] || Returns the point N percent between the 2 given points. (N is equal to or between 0 and 1) Ex, mix(V1, V2, 0.5) will return the point in the middle of points V1 and V2.
|-
|positive(V) || [[Type-Vector.png]] || Returns a vector containing the positive value of each vector component, equivalent to abs(N)
|-
|inrange(V,V<sub>min</sub>,V<sub>max</sub>) || [[Type-Number.png]] || Returns 1 if each component of V is between (or is equal to) the components of V<sub>min</sub> and V<sub>max</sub>
|-
|toRad(V) || [[Type-Vector.png]] || Converts the vector's magnitude from degrees to radians 
|-
|toDeg(V) || [[Type-Vector.png]] || Converts the vector's magnitude from radians to degrees
|-
|V:length() || [[Type-Number.png]] || Gets the length of the vector
|-
|V:length2() || [[Type-Number.png]] || Gets the squared length of the vector
|-
|V:distance(V) || [[Type-Number.png]] || Gets the distance between vectors
|-
|V:distance2(V) || [[Type-Number.png]] || Gets the squared distance between vectors
|-
|V:normalized() || [[Type-Vector.png]] || Gets the normalized vector
|-
|V:dot(V) || [[Type-Number.png]] || Gets the vector dot (scalar) product
|-
|V:outerProduct(V) || [[Type-Matrix.png]] || Gets the outer product (tensor product) and returns a matrix (tensor) 
|-
|V:x() || [[Type-Number.png]] || Gets the x component of the vector
|-
|V:y() || [[Type-Number.png]] || Gets the y component of the vector
|-
|V:z() || [[Type-Number.png]] || Gets the z component of the vector
|-
|V:w() || [[Type-Number.png]] || Gets the w component of the vector
|-
|V:setX(N) || [[Type-Vector.png]] || Returns a copy of the vector with X replaced (use as Vec = Vec:setX(...))
|-
|V:setY(N) || [[Type-Vector.png]] || Returns a copy of the vector with Y replaced (use as Vec = Vec:setY(...))
|-
|V:setZ(N) || [[Type-Vector.png]] || Returns a copy of the vector with Z replaced (use as Vec = Vec:setZ(...))
|-
|V:setW(N) || [[Type-Vector.png]] || Returns a copy of the vector with W replaced (use as Vec = Vec:setW(...))
|-
|V:toString() || [[Type-String.png]] || Gets the vector nicely formatted as a string "[X,Y,Z]"
|-
|}

===Matrix===
'''Developed by:''' Jimlad

2x2, 3x3 and 4x4 matrices are now supported in Expression 2. These are for more advanced manipulations involving vectors and numbers. As with vectors, for those with the relevant knowledge these can be very useful tools.

'''Basic operations supported:'''
* Matrix addition and subtraction
* Multiplication by scalars, vectors and matrices
* Division by a scalar
* Exponentiation (only integers between -1 and 2)
* Delta of a matrix (returns a matrix)

''NOTES:''

Similarly to vectors, 3x3 matrix commands are referred to using '''"matrix"''', whereas 2x2 and 4x4 matrix commands use '''"matrix2"''' and '''"matrix4"'''

The "set" and "swap" functions are like the 3D vector "set" functions; they ''do not'' affect the original matrix.

Remember that operations will only work on vectors/matrices of a similar size. You cannot, for example, multiply a 3x3 matrix by a 2D vector. Also, all vectors are treated as column vectors for the purposes of matrices, so M*V will return a vector but V*M is undefined.

====2x2 Matrix Commands====
Functions specific to 2x2 matrices
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|identity2() || [[Type-Matrix2.png]] || Creates a 2x2 identity matrix
|-
|matrix2() || [[Type-Matrix2.png]] || Creates a 2x2 zero matrix
|-
|matrix2(N,N,N,N) || [[Type-Matrix2.png]] || Creates a matrix with values in order (i.j) of: (1,1), (1,2), (2,1), (2,2)
|-
|matrix2(V2,V2) || [[Type-Matrix2.png]] || Creates a matrix with vectors by columns
|-
|matrix2(M) || [[Type-Matrix2.png]] || Converts a 3x3 matrix into a 2x2 matrix - all (i,3) and (3,j) are omitted
|-
|matrix2(M4) || [[Type-Matrix2.png]] || Converts a 4x4 matrix into a 2x2 matrix - all (i,3), (i,4), (3,j) and (4,j) are omitted
|-
|M2:swapRows() || [[Type-Matrix2.png]] || Swaps rows
|-
|M2:swapColumns() || [[Type-Matrix2.png]] || Swaps columns
|-
|M2:setRow(N,N,N) || [[Type-Matrix2.png]] || Sets the values of a row. The first argument given specifies the row(j), the following arguments are the values 1j, 2j
|-
|M2:setRow(N,V2) || [[Type-Matrix2.png]] || Sets the values of a row. The first argument given specifies the row, the vector contains the values to set
|-
|M2:setColumn(N,N,N) || [[Type-Matrix2.png]] || Sets the values of a column. The first argument given specifies the column(i), the following arguments are the values i1, i2
|-
|M2:setColumn(N,V2) || [[Type-Matrix2.png]] || Sets the values of a column. The first argument given specifies the column, the vector contains the values to set
|-
|}

====3x3 Matrix Commands====
Functions specific to 3x3 matrices
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|identity() || [[Type-Matrix.png]] || Creates a 3x3 identity matrix
|-
|matrix() || [[Type-Matrix.png]] || Creates a 3x3 zero matrix
|-
|matrix(N<sub>1</sub>,N<sub>2</sub>... N<sub>9</sub>) || [[Type-Matrix.png]] || Creates a matrix with 9 values in the following order (i.j): (1,1), (1,2), (1,3), (2,1) etc.
|-
|matrix(V,V,V) || [[Type-Matrix.png]] || Creates a matrix with vectors by columns
|-
|rowMatrix(V,V,V) || [[Type-Matrix.png]] || Creates a matrix with vectors by rows
|-
|matrix(M2) || [[Type-Matrix.png]] || Converts a 2x2 matrix into a 3x3 matrix - all (i,3) and (3,j) are filled with 0's
|-
|matrix(M4) || [[Type-Matrix.png]] || Converts a 4x4 matrix into a 3x3 matrix - all (i,4) and (4,j) are omitted
|-
|M:swapRows(N,N) || [[Type-Matrix.png]] || Swaps the two rows specified
|-
|M:swapColumns(N,N) || [[Type-Matrix.png]] || Swaps the two columns specified
|-
|M:setRow(N,N,N,N) || [[Type-Matrix.png]] || Sets the values of a row. The first argument given specifies the row(j), the following arguments are the values 1j, 2j, 3j
|-
|M:setRow(N,V) || [[Type-Matrix.png]] || Sets the values of a row. The first argument given specifies the row, the vector contains the values to set
|-
|M:setColumn(N,N,N,N) || [[Type-Matrix.png]] || Sets the values of a column. The first argument given specifies the column(i), the following arguments are the values i1, i2, i3
|-
|M:setColumn(N,V) || [[Type-Matrix.png]] || Sets the values of a column. The first argument given specifies the column, the vector contains the values to set
|-
|M:setDiagonal(N,N,N) || [[Type-Matrix.png]] || Sets the elements of the leading diagonal
|-
|M:setDiagonal(V) || [[Type-Matrix.png]] || Sets the elements of the leading diagonal from the components of a vector
|-
|matrix(E) || [[Type-Matrix.png]] || Creates a reference frame matrix from an entity's local direction vectors by columns in the order ( x, y, z )
|-
|matrix(A) || [[Type-Matrix.png]] || Returns a 3x3 reference frame matrix as described by the angle ''A''. Multiplying by this matrix will be the same as rotating by the given angle.
|-
|M:toAngle() || [[Type-Angle.png]] || Returns an angle derived from a 3x3 rotation matrix
|-
|M:x() || [[Type-Vector.png]] || Returns the local x direction vector from a 3x3 coordinate reference frame matrix ( same as M:column(1) )
|-
|M:y() || [[Type-Vector.png]] || Returns the local y direction vector from a 3x3 coordinate reference frame matrix ( same as M:column(2) )
|-
|M:z() || [[Type-Vector.png]] || Returns the local z direction vector from a 3x3 coordinate reference frame matrix ( same as M:column(3) )
|-
|mRotation(V,N) || [[Type-Matrix.png]] || Creates a 3x3 rotation matrix, where the vector is the axis of rotation, and the number is the angle (anti-clockwise) in degrees. Example*: to rotate a vector (7,8,9) by 50 degrees about the axis (1,1,0), you would write V = mRotation(vec(1,1,0), 50) * vec(7,8,9)
|-
|}
''*'' If you want to create a rotation matrix about the axes (1,0,0), (0,1,0) or (0,0,1), either use the V:rotate function, or construct a standard [http://en.wikipedia.org/wiki/Rotation_matrix#Dimension_three rotation matrix].

====4x4 Matrix Commands====
Functions specific to 4x4 matrices
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|identity4() || [[Type-Matrix4.png]] || Creates a 4x4 identity matrix
|-
|matrix4() || [[Type-Matrix4.png]] || Creates a 4x4 zero matrix
|-
|matrix4(N<sub>1</sub>,N<sub>2</sub>... N<sub>16</sub>) || [[Type-Matrix4.png]] || Creates a matrix with 16 values in the following order (i.j): (1,1), (1,2), (1,3), (1,4), (2,1) etc.
|-
|matrix4(V4,V4,V4,V4) || [[Type-Matrix4.png]] || Creates a matrix with vectors by columns
|-
|rowMatrix4(V4,V4,V4,V4) || [[Type-Matrix4.png]] || Creates a matrix with vectors by rows
|-
|matrix4(M2) || [[Type-Matrix4.png]] || Converts a 2x2 matrix into a 4x4 matrix - all (i,3), (i,4), (3,j) and (4,j) are filled with 0's
|-
|matrix4(M2,M2,M2,M2) || [[Type-Matrix4.png]] || Constructs a 4x4 matrix from four 2x2 matrices
|-
|matrix4(M) || [[Type-Matrix4.png]] || Converts a 3x3 matrix into a 4x4 matrix - all (i,4) and (4,j) are filled with 0's
|-
|M4:swapRows(N,N) || [[Type-Matrix4.png]] || Swaps the two rows specified
|-
|M4:swapColumns(N,N) || [[Type-Matrix4.png]] || Swaps the two columns specified
|-
|M4:setRow(N,N,N,N,N) || [[Type-Matrix4.png]] || Sets the values of a row. The first argument given specifies the row(j), the following arguments are the values 1j, 2j, 3j, 4j
|-
|M4:setRow(N,V4) || [[Type-Matrix4.png]] || Sets the values of a row. The first argument given specifies the row, the vector contains the values to set
|-
|M4:setColumn(N,N,N,N,N) || [[Type-Matrix4.png]] || Sets the values of a column. The first argument given specifies the column(i), the following arguments are the values i1, i2, i3, i4
|-
|M4:setColumn(N,V4) || [[Type-Matrix4.png]] || Sets the values of a column. The first argument given specifies the column, the vector contains the values to set
|-
|M4:setDiagonal(N,N,N,N) || [[Type-Matrix4.png]] || Sets the elements of the leading diagonal
|-
|M4:setDiagonal(V4) || [[Type-Matrix4.png]] || Sets the elements of the leading diagonal from the components of a vector
|-
|matrix4(E) || [[Type-Matrix4.png]] || Creates a 4x4 reference frame matrix from an entity's local direction vectors by columns in the order (x, y, z, pos), with the bottom row (0,0,0,1)
|-
|matrix4(A) || [[Type-Matrix4.png]] || Returns a 4x4 reference frame matrix as described by the angle ''A''. Multiplying by this matrix will be the same as rotating by the given angle.
|-
|matrix4(A,V) || [[Type-Matrix4.png]] || Returns a 4x4 reference frame matrix as described by the angle ''A'' and the position ''V''. Multiplying by this matrix will be the same as rotating by the given angle and offsetting by the given vector.
|-
|M4:x() || [[Type-Vector.png]] || Returns the local x direction vector from a 4x4 coordinate reference frame matrix
|-
|M4:y() || [[Type-Vector.png]] || Returns the local y direction vector from a 4x4 coordinate reference frame matrix
|-
|M4:z() || [[Type-Vector.png]] || Returns the local z direction vector from a 4x4 coordinate reference frame matrix
|-
|M4:pos() || [[Type-Vector.png]] || Returns the position vector from a 4x4 coordinate reference frame matrix
|-
|inverseA(M4) || [[Type-Matrix4.png]] || Finds the matrix inverse of a standard 4x4 affine transformation matrix ( the type created by matrix4(E) ). This should only be used on matrices with a particular format, where the top left 3x3 specifies rotation, the rightmost 3-column specifies translation, and the bottom row is (0,0,0,1)
|-
|}

====Common Matrix Commands====
Functions that apply to 2x2, 3x3 and 4x4 matrices. They are written here in terms of 3x3 matrices, but apply to 2x2's and 4x4's in the same way.

Operations will only return vectors/matrices of similar sizes. For example, the row() function on a 2x2 matrix will return a 2D vector

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|M:row(N) || [[Type-Vector.png]] || Returns the row as a vector
|-
|M:column(N) || [[Type-Vector.png]] || Returns the column as a vector
|-
|M:element(N,N) || [[Type-Number.png]] || Returns the element with indices (i,j)
|-
|M:setElement(N,N,N) || [[Type-Matrix.png]] || Sets an element's value. The first two arguments specify the indices (i,j), the third argument is the value to set it to
|-
|M:swapElements(N,N,N,N) || [[Type-Matrix.png]] || Swaps two elements, specified by indices ( i<sub>1</sub>, j<sub>1</sub>, i<sub>2</sub>, j<sub>2</sub> )
|-
|diagonal(M) || [[Type-Vector.png]] || Returns a vector comprising the elements along the leading diagonal
|-
|trace(M) || [[Type-Number.png]] || Returns the trace of a matrix
|-
|det(M) || [[Type-Number.png]] || Returns the determinant of a matrix (Does not work for 4x4 matrices)
|-
|transpose(M) || [[Type-Matrix.png]] || Returns the transpose of a matrix
|-
|adj(M) || [[Type-Matrix.png]] || Returns the adjugate of a matrix (Does not work for 4x4 matrices)
|
|}
''NOTE:'' To get the inverse of a matrix, simply raise the matrix to the power of -1. Use this sparingly as it can be computationally expensive! Remember that if your matrix is orthogonal (e.g. rotation matrices), the inverse is equal to the transpose, so use the transpose instead if you can.
Inverse is not available for 4x4 matrices. Instead, see usage of the inverseA(M4) function.

===Angle===
Like 3 different directions can be expressed as a Vector, the angles of Pitch, Yaw and Roll can be expressed as an angle Vector. This in the least has the advantage that when performing functions which use angles, such as vector rotation or creating vectors from angles, you don't have to write the Pitch, Yaw and Roll components, only the Angle.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|ang(N,N,N) || [[Type-Angle.png]] || Makes an angle
|-
|ang() || [[Type-Angle.png]] || Same as ang(0,0,0)
|-
|ang(V) || [[Type-Angle.png]] || Changes a vector variable into an angle variable
|-
|ceil(A) || [[Type-Angle.png]] || Rounds PYR up to the nearest integer
|-
|ceil(A,N) || [[Type-Angle.png]] || Rounds PYR up to argument 2's decimal precision
|-
|floor(A) || [[Type-Angle.png]] || Rounds PYR down to the nearest integer
|-
|floor(A,N) || [[Type-Angle.png]] || Rounds PYR down to argument 2's decimal precision
|-
|round(A) || [[Type-Angle.png]] || Rounds PYR to the nearest integer
|-
|round(A,N) || [[Type-Angle.png]] || Rounds PYR to argument 2's decimal precision
|-
|mod(A,N) || [[Type-Angle.png]] || Returns the remainder after PYR have been divided by argument 2
|-
|mod(A,A) || [[Type-Angle.png]] || Returns the remainder after the components of angle 1 have been divided by the components of angle 2
|-
|clamp(A,A,A) || [[Type-Angle.png]] || Clamps angle 1's PYR between the PYR of angle 2(min) and angle 3(max)
|-
|clamp(A,N,N) || [[Type-Angle.png]] || Clamps angle 1's PYR between argument 2(min) and argument 3(max)
|-
|mix(A,A,N) || [[Type-Angle.png]] || Combines angle 1's PYR with angle 2's PYR by a proportion given by argument 3 (between 0 and 1)
|-
|shiftL(A) || [[Type-Angle.png]] || Shifts the angle's components left:  shiftL( p,y,r ) = ( y,r,p )
|-
|shiftR(A) || [[Type-Angle.png]] || Shifts the angle's components right:  shiftR( p,y,r ) = ( r,p,y )
|-
|inrange(A,A<sub>min</sub>,A<sub>max</sub>) || [[Type-Number.png]] || Returns 1 if each component of A is between (or is equal to) the components of A<sub>min</sub> and A<sub>max</sub>
|-
|toRad(A) || [[Type-Angle.png]] || Converts the angle's magnitude from degrees to radians 
|- 
|toDeg(A) || [[Type-Angle.png]] || Converts the angle's magnitude from radians to degrees 
|- 
| bgcolor="SteelBlue" |  || bgcolor="SteelBlue" |  || bgcolor="SteelBlue" | 
|-
|angnorm(A) || [[Type-Angle.png]] || Gets the normalized angle of an angle
|-
|angnorm(N) || [[Type-Number.png]] || Gets the normalized angle of a number
|-
|A:pitch() || [[Type-Number.png]] || Gets the pitch of the angle
|-
|A:yaw() || [[Type-Number.png]] || Gets the yaw of the angle
|-
|A:roll() || [[Type-Number.png]] || Gets the roll of the angle
|-
|A:setPitch(N) || [[Type-Angle.png]] || Returns a copy of the angle with Pitch replaced (use as Ang = Ang:setPitch(...)) 
|-
|A:setYaw(N) || [[Type-Angle.png]] || Returns a copy of the angle with Yaw replaced (use as Ang = Ang:setYaw(...)) 
|-
|A:setRoll(N) || [[Type-Angle.png]] || Returns a copy of the angle with Roll replaced (use as Ang = Ang:setRoll(...)) 
|-
|A:toString() || [[Type-String.png]] || Gets the angle nicely formatted as a string "[P,Y,R]"
|-
|A:forward() || [[Type-Vector.png]] || Gets the forward vector of the '''angle''' (This can also be known as the direction vector).
|-
|A:right() || [[Type-Vector.png]] || Gets the right vector of the '''angle'''.
|-
|A:up() || [[Type-Vector.png]] || Gets the up vector of the '''angle'''.
|-
|A:rotateAroundAxis(V,N) || [[Type-Angle.png]] || Returns the angle A rotated around vector V by N degrees.
|-
|}

===Table===
Tables are a way to store variables. You can think of a table as a list of data, where each data is addressed with either a number or a string.
Tables can contain any datatype, including other tables.

Assigning one table variable to equal another will make them both refer to the same table. If you want to make a new copy of a table which will thereafter be set and retrieved from independently of the original table, you must use clone().<br>

*[https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index3edb.html#Table-RAM_.28by_Magos_Mechanicus.29 Table-RAM by Magos Mechanicus]

In the interest of brevity, some commands which have many variants are shown as a pattern. &lt;type&gt; may be substituted with the capitalized name of any supported datatype, and * is the corresponding datatype symbol. For instance, T:push&lt;type&gt;(*) can mean T:pushNumber(N), or T:pushString(S).
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
| table(...) || [[Type-Table.png]] || Creates a table with the specified variables (the variables will have numerical indexes).
|-
| '''Common''' || &nbsp; || These functions affect variables indexed by both strings and numbers.
|-
| T:clear() || &nbsp; || Clears the table.
|-
| T:count() || [[Type-Number.png]] || Returns the number of variables in the table.
|-
| invert(T) || [[Type-Table.png]] || Inverts the table, creating a lookup table.
|-
| T:flip() || [[Type-Table.png]] || 'Flips' the strings and numbers of the table (ignores other variables).
|-
| T:typeids() || [[Type-Table.png]] || Returns a table with the type IDs of the variables in the table.
|-
| T:remove(S/N) || &nbsp; || Removes the variable with the specified index. If the key is a number, all sequential keys will be moved down to fill the gap.
|-
| T:remove*(S/N) || * || Removes the variable at the specified index, with the specified type, and returns it. If the key is a number, all sequential keys will be moved down to fill the gap.
|-
| T:clipToTypeid(S) || [[Type-Table.png]] || Removes all variables not of the specified type.
|-
| T:clipFromTypeid(S) || [[Type-Table.png]] || Removes all variables of the specified type.
|-
| T:clone() || [[Type-Table.png]] || Returns an independent copy of the table.
|-
| T:id() || [[Type-String.png]] || Returns a unique identifier for the table. Useful for invert(T).
|-
| T:toString() || [[Type-String.png]] || Returns the table as a human readable string.
|-
| T:add(T2) ||[[Type-Table.png]] || Returns T with the contents of T2 added to the end. Pushes numerical indexes to the end of T, and only writes string indexes which don't exist on T.
|-
| T:merge(T2) || [[Type-Table.png]] || Merges T2 with T. Any variables with the same indexes are overwritten by T2's variables.
|-
| T:difference(T2) || [[Type-Table.png]] || Removes all variables with keys that exist in T2.
|-
| T:intersect(T2) || [[Type-Table.png]] || Removes all variables with keys which don't exist in T2.
|-
| T[S/N,type] || * || Retrieves the variable from the table at the specified index and with the specified type.
|-
| T[S/N,type] = X || * || Saves the variable in the table at the specified index and with the specified type.
|-
| '''Number indexes''' || &nbsp; || These functions only affect the variables indexed by numbers.
|-
| T:pop() || &nbsp; || Removes the last variable.
|-
| T:pop*() || * || Removes and returns the last variable.
|-
| T:min() || [[Type-Number.png]] || Returns the smallest number.
|-
| T:max() || [[Type-Number.png]] || Returns the largest number.
|-
| T:minIndex() || [[Type-Number.png]] || Returns the index of the smallest number.
|-
| T:maxIndex() || [[Type-Number.png]] || Returns the index of the largest number.
|-
| T:typeidsArray() || [[Type-Array.png]] || Returns an array with the IDs of the variables with numerical indexes.
|-
| T:toArray() || [[Type-Array.png]] || Converts the table into an array (discards all string indexes, tables, and arrays).
|-
| T:concat() || [[Type-String.png]] || Concatenates all values and returns the result. Behavior is undefined for vectors/angles/matrices and similar types.
|-
| T:concat(S) || [[Type-String.png]] || Concatenates all values with the specified string in between each, and returns the result.
|-
| T:concat(N) || [[Type-String.png]] || Concatenates all values, starting at index nr N, and returns the result.
|-
| T:concat(S,N) || [[Type-String.png]] || Concatenates all values, starting at index nr N, and with string S in between each.
|-
| T:concat(N,N) || [[Type-String.png]] || Concatenates all values, starting at index N1 and ending at N2.
|-
| T:concat(S,N,N) || [[Type-String.png]] || Concatenates all values, with the specified string in between each. Starts at index N1, and ends at N2.
|-
| T:push*(*) || * || Adds the variable to the end of the table.
|-
| T:insert*(N,*) || * || Inserts the variable at the specified position. Moves all other indexes up one step to compensate. Maximum index possible is 2^31, minimum is 0.
|-
| T:unshift*(*) || * || Adds the data to the beginning of the table. Will move all other entries up one step to compensate.
|-
| T:shift() || &nbsp; || Deletes the first element of the table; all other entries will move down one address
|-
| T:exists(N) || [[Type-Number.png]] || Returns 1 if any variable exists at the index N, else returns 0.
|-
| '''String indexes''' || &nbsp; || These functions only affect the variables indexed by strings.
|-
| invert(R) || [[Type-Table.png]] || Inverts the array, creating a lookup table.
|-
| T:keys() || [[Type-Array.png]] || Returns an array with the keys of the table.
|-
| T:values() || [[Type-Array.png]] || Returns an array with the values of the table (tables and arrays, which arrays do not support, are discarded).
|-
| T:exists(S) || [[Type-Number.png]] || Returns 1 if any variable exists at the index S, else returns 0.
|-
|}

===Array===
''Thanks to'': Erkle

Same as table, but with much less memory footprint and is numerically indexed instead. It is similar to E1's packet support.
Arrays can contain any datatype except table and array.

The index 0 and even negative and non-integer indices can be used, but to get the most out of the array functions it is advisable to start at index 1 and not to leave any gaps.

If you don't follow these guidelines, push/pop/count might misbehave.

Arrays are limited to 1048576 elements by default.

In the interest of brevity, some commands which have many variants are shown as a pattern. &lt;type&gt; may be substituted with the capitalized name of any supported datatype, and * is the corresponding datatype symbol. For instance, R:push&lt;type&gt;(*) can mean R:pushNumber(N), or R:pushString(S).

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
| array() || [[Type-Array.png]] || Creates an empty array
|-
| array(...) || [[Type-Array.png]] || Constructs an array with the given values as elements. If you specify types that are not supported by the array data type, the behaviour is undefined.
Example: R = array( 5, 8, 8, "string", vec( 85,47,10 ) )
|-
| R:clone() || [[Type-Array.png]] || Creates an independant copy of an array
|-
| R:count() || [[Type-Number.png]] || Returns the number of used indexes in the array
|-
| R:sum() || [[Type-Number.png]] || Adds all numbers in the array together and returns result
|-
| R:concat() || [[Type-String.png]] || Concatenates all values in the array and returns the result. Behavior is undefined for vectors/angles/matrices and similar types.
|-
| R:concat(S) || [[Type-String.png]] || Concatenates all values in the array with the specified string in between each, and returns the result.
|-
| R:concat(N) || [[Type-String.png]] || Concatenates all values in the array, starting at index nr N, and returns the result.
|-
| R:concat(S,N) || [[Type-String.png]] || Concatenates all values in the array, starting at index nr N, and with string S in between each.
|-
| R:concat(N,N) || [[Type-String.png]] || Concatenates all values in the array, starting at index N1 and ending at N2.
|-
| R:concat(S,N,N) || [[Type-String.png]] || Concatenates all values in the array, with the specified string in between each. Starts at index N1, and ends at N2.
|-
| R:average() || [[Type-Number.png]] || Gives the average of all numbers in array
|-
| R:min() || [[Type-Number.png]] || Returns the smallest number in array
|-
| R:minIndex() || [[Type-Number.png]] || Returns the index of the smallest number in array
|-
| R:max() || [[Type-Number.png]] || Returns the largest number in array
|-
| R:maxIndex() || [[Type-Number.png]] || Returns the index of the largest number in array
|-
| <s>R:&lt;type&gt;(N)</s>	 || * || Deprecated. Use R[N,&lt;type&gt;] instead.
|-
| <s>R:set&lt;type&gt;(N,*)</s> || &nbsp; || Deprecated. Use R[N,&lt;type&gt;]=X instead.
|-
| R[N,&lt;type&gt;]     || &lt;type&gt; || Retrieves the array element indexed with the number. Returns the default value for the datatype if the element is nil.
|-
| R[N,&lt;type&gt;]=* || &nbsp; || Saves Something into the N index of the array. Works exactly like a variable or persist.
|-
| R:push&lt;type&gt;(*) || &nbsp; || Saves the data at the end of the array
|-
| R:pop&lt;type&gt;() || * || Deletes and returns the last entry in the array. Be sure not to use popNumber() on a vector or similar, as the data may be lost
|-
| R:pop() || &nbsp; || Deletes the last entry in the array
|-
| R:unshift&lt;type&gt;(*) || &nbsp; || Adds the data to the beginning of the array. Will move all other entries up one address
|-
| R:shift&lt;type&gt;() || * || Deletes and returns the first element of the array, moving other entries down one address to compensate.
|-
| R:shift() || &nbsp; || Deletes the first element of the array; all other entries will move down one address
|-
| R:insert&lt;type&gt;(N,*) || * || Inserts the data into the specified index; all entries after this index will move up to compensate. Maximum index possible is 2^31, minimum is 0.
|-
| R:remove&lt;type&gt;(N) || * || Deletes and returns the specified entry, moving subsequent entries down to compensate
|-
| R:remove(N) || &nbsp; || Deletes the specified entry, moving subsequent entries down to compensate
|-
| R:exists(N) || [[Type-Number.png]] || Returns 1 if any variable exists at the index N, else returns 0.
|-
| R:add(R2) || [[Type-Array.png]] || Adds the contents of R2 to R.
|-
| R:merge(R2) || [[Type-Array.png]] || Merges R2 with R (identical indexes are overwritten).
|-
|}

===Bone===
'''Developed by:''' TomyLobo

This extension gives E2 support for '''bone''' entities. A '''bone''' can be any part of any ragdoll (head, left arm, right leg, etc).<br />
You can get a bone's position, orientation, velocity, etc, much like with regular props (although some things are missing).

Array and table functions for bones are also provided.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|E:bone(N) || [[Type-Bone.png]] || Returns ''E'''s ''N''th bone
|-
|E:bones() || [[Type-Array.png]] || Returns an array containing all of ''E'''s bones. This array's first element has the index 0!
|-
|E:boneCount() || [[Type-Number.png]] || Returns ''E'''s number of bones
|-
|nobone() || [[Type-Bone.png]] || Returns an invalid bone
|-
|E:aimBone() || [[Type-Bone.png]] || Returns the bone the player is currently aiming at
|-
|B:entity() || [[Type-Entity.png]] || Returns the entity ''B'' belongs to
|-
|B:index() || [[Type-Number.png]] || Returns ''B'''s index in the entity it belongs to. Returns -1 if the bone is invalid or an error occured
|-
|B:pos() || [[Type-Vector.png]] || Returns ''B'''s position
|-
|B:forward() || [[Type-Vector.png]] || Returns a vector describing ''B'''s forward direction
|-
|B:right() || [[Type-Vector.png]] || Returns a vector describing ''B'''s right direction
|-
|B:up() || [[Type-Vector.png]] || Returns a vector describing ''B'''s up direction
|-
|B:vel() || [[Type-Vector.png]] || Returns ''B'''s velocity
|-
|B:velL() || [[Type-Vector.png]] || Returns ''B'''s velocity in local coordinates
|-
|B:toWorld(V) || [[Type-Vector.png]] || Transforms ''V'' from local coordinates (as seen from ''B'') to world coordinates
|-
|B:toLocal(V) || [[Type-Vector.png]] || Transforms ''V'' from world coordinates to local coordinates (as seen from ''B'')
|-
|B:angVel() || [[Type-Angle.png]] || Returns ''B'''s angular velocity
|-
|B:angles() || [[Type-Angle.png]] || Returns ''B'''s pitch, yaw and roll angles
|-
|B:bearing(V) || [[Type-Number.png]] || Returns the bearing (yaw) from ''B'' to ''V''
|-
|B:elevation(V) || [[Type-Number.png]] || Returns the elevation (pitch) from ''B'' to ''V''
|-
|B:mass() || [[Type-Number.png]] || Returns ''B'''s mass
|-
|B:massCenter() || [[Type-Vector.png]] || Returns ''B'''s Center of Mass
|-
|B:massCenterL() || [[Type-Vector.png]] || Returns ''B'''s Center of Mass in local coordinates
|-
|B:setMass(N) || &nbsp; || Sets ''B'''s mass (between 0.001 and 50,000)
|-
|B:inertia() || [[Type-Vector.png]] || Gets the principal components of ''B'''s inertia tensor in the form vec(Ixx, Iyy, Izz)
|-
|B:applyForce(V) || &nbsp; || Applies force to ''B'' according to ''V'''s direction and magnitude
|-
|B:applyOffsetForce(V,V2) || &nbsp; || Applies force to ''B'' according to ''V'' from the location of ''V2''
|-
|B:applyAngForce(A) || &nbsp; || Applies torque to ''B'' according to ''A''
|-
|B:applyTorque(V) || &nbsp; || Applies torque to ''B'' according to the given local vector ''V'', representing the torque axis, magnitude and direction
|-
|B:isFrozen() || [[Type-Number.png]] || Returns 1 if ''B'' is frozen, 0 otherwise
|}

===Wirelink===
Wirelinks are an alternative to normal wires that offer a number of advantages. Any number of inputs or outputs on a component can be manipulated with one Wirelink, and you can also use it to retrieve the entity of a wirelinked component. 
Since all Wirelinks are capable of two-way communication, wirelinks are not clear-cut inputs or outputs. As such, to avoid ambiguity wirelinks which the expression should be able to manipulate are always declared in the @inputs of the expression. To connect this input to another component, you must use the Wirelink tool on the component to create a new output on it of the type Wirelink, then wire the input to the output as normal.

Equal and Not Equal operators are available.
XWL here means the Wirelink input.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|XWL:isHiSpeed() || [[Type-Number.png]] || Returns true if the linked component is high-speed capable.
|-
|XWL:entity() || [[Type-Entity.png]] || Returns the entity of the linked component.
|-
|XWL:hasInput(S) || [[Type-Number.png]] || Returns true if the linked component has an input of the specified name.
|-
|XWL:hasOutput(S) || [[Type-Number.png]] || Returns true if the linked component has an output of the specified name.
|-
| XWL[S,&lt;type&gt;]     || &lt;type&gt; ||  Retrieves the component's output of the specified name.
|-
| XWL[S,&lt;type&gt;]=X || &nbsp; || Sets the component's input of the specified name equal to X.
|-
|<s>XWL:setNumber(S,N)</s> || &nbsp; || Deprecated. Use XWL[S,number]=X instead.
|-
|<s>XWL:number(S)</s> || [[Type-Number.png]] || Deprecated. Use XWL[S,number] instead.
|-
|<s>XWL:setVector(S,V)</s> || &nbsp; || Deprecated. Use XWL[S,vector]=X instead.
|-
|<s>XWL:vector(S)</s> || [[Type-Vector.png]] || Deprecated. Use XWL[S,vector] instead.
|-
|<s>XWL:setString(S,S)</s> || &nbsp; || Deprecated. Use XWL[S,string]=X instead.
|-
|<s>XWL:string(S)</s> || [[Type-String.png]] || Deprecated. Use XWL[S,string] instead.
|-
|XWL:setXyz(V) || &nbsp; || Sets the X/Y/Z to the corresponding values in the vector.
|-
|XWL:xyz() || [[Type-Vector.png]] || Retrieves the X/Y/Z as the corresponding values in the vector.
|-
|<s>XWL:setEntity(S,E)</s> || &nbsp; || Deprecated. Use XWL[S,entity]=X instead.
|-
|<s>XWL:entity(S)</s> || [[Type-Entity.png]] || Deprecated. Use XWL[S,entity] instead.
|-
|<s>XWL:writeCell(N,N)</s> || [[Type-Number.png]] || Deprecated. Use XWL[N]=X instead.
|-
|<s>XWL:readCell(N)</s> || [[Type-Number.png]] || Deprecated. Use XWL[N] instead.
|-
| XWL[N]     || [[Type-Number.png]] ||  Returns contents of the specified memory cell.
|-
| XWL[N]=X || &nbsp; || Writes the value to the memory cell specified by the index.
|-
|XWL:writeString(S,N,N) || &nbsp; || A helper function for using the [https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index348c.html Wired Console Screen]. The string will be written to the screen in white text on black background. The number arguments specify the starting position - X/Horizontal (0-29 recommended) and Y/vertical (0-17).
|-
|XWL:writeString(S,N,N,N) || &nbsp; || As above, with an extra argument for the text colour. This is in the form of a 3-digit RGB code. 0 is black, while 999 is white, 900 is pure red and so on.
|-
|XWL:writeString(S,N,N,N,N) || &nbsp; || As above, with an extra argument for background colour. 3-digit RGB again.
|-
|XWL:writeString(S,N,N,N,N,N) || &nbsp; || As above, with an extra argument for flashing text. 0 or 1 is recommended.
|-
|XWL:writeString(N,S) || [[Type-Number.png]] || Writes a null-terminated string to the given address. Returns the next free address or 0 on failure.
|-
|XWL:readString(N) || [[Type-String.png]] || Reads a null-terminated string from the given address. Returns an empty string on failure.
|-
|XWL:writeArray(N,R) || [[Type-Number.png]] || Writes an array's elements into a piece of memory. Strings and sub-tables (angles, vectors, matrices) are written as pointers to the actual data. Strings are written null-terminated.
|-
|XWL:writeTable(N,T) || [[Type-Number.png]] || Same as writeArray, except it uses the numerically indexed variables of the table instead.
|-
|XWL:inputs() || [[Type-Array.png]] || Returns an array of all the inputs that ''XWL'' has without their types. Returns an empty array if it has none
|-
|XWL:outputs() || [[Type-Array.png]] || Returns an array of all the outputs that ''XWL'' has without their types. Returns an empty array if it has none
|-
|XWL:inputType(S) || [[Type-String.png]] || Returns the type of input that ''S'' is in lowercase. ( "NORMAL"  is changed to "number" )
|-
|XWL:outputType(S) || [[Type-String.png]] || Returns the type of output that ''S'' is in lowercase. ( "NORMAL"  is changed to "number" )
|-
|}

===Complex===
'''Developed by:''' Fizyk

Complex numbers are an extension of real numbers to include roots of negative numbers as well.<br />
They support all basic operations, like addition, subtraction, multiplication, division and raising to a power. Also operations with real numbers are supported, like N+C etc.<br />
There are comparison operators == and !=, no < and > though, as those are undefined for complex numbers.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|comp() || [[Type-ComplexNumber.png]] || Returns complex zero
|-
|comp(N) || [[Type-ComplexNumber.png]] || Converts a real number to complex (returns complex number with real part ''N'' and imaginary part 0)
|-
|comp(N,N<sub>2</sub>) || [[Type-ComplexNumber.png]] || Returns ''N''+''N<sub>2</sub>''*i
|-
|i() || [[Type-ComplexNumber.png]] || Returns the imaginary unit i
|-
|i(N) || [[Type-ComplexNumber.png]] || Returns ''N''*i
|-
|abs(C) || [[Type-ComplexNumber.png]] || Returns the absolute value of ''C''
|-
|arg(C) || [[Type-ComplexNumber.png]] || Returns the argument of ''C''
|-
|conj(C) || [[Type-ComplexNumber.png]] || Returns the conjugate of ''C''
|-
|real(C) || [[Type-Number.png]] || Returns the real part of ''C''
|-
|imag(C) || [[Type-Number.png]] || Returns the imaginary part of ''C''
|-
|exp(C) || [[Type-ComplexNumber.png]] || Raises Euler's constant e to the power of ''C''
|-
|log(C) || [[Type-ComplexNumber.png]] || Calculates the natural logarithm of ''C''
|-
|log(C,C<sub>2</sub>) || [[Type-ComplexNumber.png]] || Calculates the logarithm of ''C<sub>2</sub>'' to a complex base ''C''
|-
|log(N,C) || [[Type-ComplexNumber.png]] || Calculates the logarithm of ''C'' to a real base ''N''
|-
|log2(C) || [[Type-ComplexNumber.png]] || Calculates the logarithm of ''C'' to base 2
|-
|log10(C) || [[Type-ComplexNumber.png]] || Calculates the logarithm of ''C'' to base 10
|-
|sqrt(C) || [[Type-ComplexNumber.png]] || Calculates the square root of ''C''
|-
|csqrt(N) || [[Type-ComplexNumber.png]] || Calculates the complex square root of the real number ''N''
|-
|sin(C) || [[Type-ComplexNumber.png]] || Calculates the sine of ''C''
|-
|cos(C) || [[Type-ComplexNumber.png]] || Calculates the cosine of ''C''
|-
|tan(C) || [[Type-ComplexNumber.png]] || Calculates the tangent of ''C''
|-
|cot(C) || [[Type-ComplexNumber.png]] || Calculates the cotangent of ''C''
|-
|sec(C) || [[Type-ComplexNumber.png]] || Calculates the secant of ''C''
|-
|csc(C) || [[Type-ComplexNumber.png]] || Calculates the cosecant of ''C''
|-
|asin(C) || [[Type-ComplexNumber.png]] || Calculates the inverse sine of ''C''
|-
|acos(C) || [[Type-ComplexNumber.png]] || Calculates the inverse cosine of ''C''
|-
|atan(C) || [[Type-ComplexNumber.png]] || Calculates the inverse tangent of ''C''
|-
|atan2(C) || [[Type-Number.png]] || Calculates the principle value of ''C''
|-
|sinh(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic sine of ''C''
|-
|cosh(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic cosine of ''C''
|-
|tanh(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic tangent of ''C''
|-
|coth(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic cotangent of ''C''
|-
|sech(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic secant of ''C''
|-
|csch(C) || [[Type-ComplexNumber.png]] || Calculates the hyperbolic cosecant of ''C''
|-
|toString(C) || [[Type-String.png]] || Formats ''C'' as a string.
|-
|C:toString() || [[Type-String.png]] || The same as toString(C).
|}

===Quaternion===
'''Developed by:''' Fizyk

Quaternions are an extension of complex numbers. Instead of a+b'''i''', they are of form a+b'''i'''+c'''j'''+d'''k''', where a, b, c, d are real numbers, and '''i''', '''j''', '''k''' are imaginary units. The imaginary units can be used as a basis in a 3D space, allowing quaternions to represent rotations.<br />
Like on real and complex numbers, on quaternions you can perform addition, subtraction, multiplication and division. Operations that take a quaternion and a real/complex number are also supported (N+Q, Q*C, etc.). Beware: quaternion multiplication isn't commutative!<br />
'''Note:''' Because multiplication isn't commutative with quaternions, there are two ways of dividing them. Q1/Q2 is the same as Q1*inv(Q2), the second way is inv(Q2)*Q1.<br />
The extension also supports multiplying quaternions by vectors for the purpose of rotations. If you want to rotate vector V using quaternion Q, use this code:<br />
V2 = vec(Q*V*inv(Q))

A short guide on quaternions can be found here: [https://web.archive.org/web/20160520180807/http://www.wiremod.com/forum/expression-2-discussion-help/14103-short-quaternions-guide.html Short quaternions guide by Fizyk]

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|quat() || [[Type-Quaternion.png]] || Creates a zero quaternion
|-
|quat(N) || [[Type-Quaternion.png]] || Creates a quaternion with real part equal to ''N''
|-
|quat(C) || [[Type-Quaternion.png]] || Creates a quaternion with real and "i" parts equal to ''C''
|-
|quat(V) || [[Type-Quaternion.png]] || Converts a vector to a quaternion (returns ''V''.x*i + ''V''.y*j + ''V''.z*k)
|-
|quat(N,N<sub>2</sub>,N<sub>3</sub>,N<sub>4</sub>) || [[Type-Quaternion.png]] || Returns ''N''+''N<sub>2</sub>''i+''N<sub>3</sub>''j+''N<sub>4</sub>''k
|-
|quat(A) || [[Type-Quaternion.png]] || Converts ''A'' to a quaternion
|-
|quat(V,V<sub>2</sub>) || [[Type-Quaternion.png]] || Creates a quaternion given forward (''V'') and up (''V<sub>2</sub>'') vectors
|-
|quat(E) || [[Type-Quaternion.png]] || Converts angle of ''E'' to a quaternion
|-
|qi() || [[Type-Quaternion.png]] || Returns quaternion i
|-
|qi(N) || [[Type-Quaternion.png]] || Returns quaternion ''N''*i
|-
|qj() || [[Type-Quaternion.png]] || Returns j
|-
|qj(N) || [[Type-Quaternion.png]] || Returns ''N''*j
|-
|qk() || [[Type-Quaternion.png]] || Returns k
|-
|qk(N) || [[Type-Quaternion.png]] || Returns ''N''*k
|-
|abs(Q) || [[Type-Number.png]] || Returns absolute value of ''Q''
|-
|conj(Q) || [[Type-Quaternion.png]] || Returns the conjugate of ''Q''
|-
|inv(Q) || [[Type-Quaternion.png]] || Returns the inverse of ''Q''
|-
|Q:real() || [[Type-Number.png]] || Returns the real component of the quaternion
|-
|Q:i() || [[Type-Number.png]] || Returns the i component of the quaternion
|-
|Q:j() || [[Type-Number.png]] || Returns the j component of the quaternion
|-
|Q:k() || [[Type-Number.png]] || Returns the k component of the quaternion
|-
|exp(Q) || [[Type-Quaternion.png]] || Raises Euler's constant e to the power ''Q''
|-
|log(Q) || [[Type-Quaternion.png]] || Calculates natural logarithm of ''Q''
|-
|qMod(Q) || [[Type-Quaternion.png]] || Changes quaternion ''Q'' so that the represented rotation is by an angle between 0 and 180 degrees (by coder0xff)
|-
|slerp(Q,Q<sub>2</sub>,N) || [[Type-Quaternion.png]] || Performs spherical linear interpolation between ''Q'' and ''Q<sub>2</sub>''. Returns ''Q'' for ''N''=0, ''Q<sub>2</sub>'' for ''N''=1
|-
|Q:forward() || [[Type-Vector.png]] || Returns vector pointing forward for ''Q''
|-
|Q:right() || [[Type-Vector.png]] || Returns vector pointing right for ''Q''
|-
|Q:up() || [[Type-Vector.png]] || Returns vector pointing up for ''Q''
|-
|qRotation(V,N) || [[Type-Quaternion.png]] || Returns quaternion for rotation about axis ''V'' by angle ''N''
|-
|qRotation(V) || [[Type-Quaternion.png]] || Construct a quaternion from the rotation vector ''V''. Vector direction is axis of rotation, magnitude is angle in degress (by coder0xff)
|-
|rotationAngle(Q) || [[Type-Number.png]] || Returns the angle of rotation in degrees (by coder0xff)
|-
|rotationAxis(Q) || [[Type-Vector.png]] || Returns the axis of rotation (by coder0xff)
|-
|rotationVector(Q) || [[Type-Vector.png]] || Returns the rotation vector - rotation axis where magnitude is the angle of rotation in degress (by coder0xff)
|-
|vec(Q) || [[Type-Vector.png]] || Converts ''Q'' to a vector by dropping the real component
|-
|matrix(Q) || [[Type-Matrix.png]] || Converts ''Q'' to a transformation matrix
|-
|Q:toAngle() || [[Type-Angle.png]] || Returns angle represented by ''Q''
|-
|toString(Q) || [[Type-String.png]] || Formats ''Q'' as a string.
|}

==Basic extensions==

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

=== Connected Entities ===

The following keywords can be used to filter connection types. If multiple keywords are used at the same time connections that match any of the filters will be filtered. Prefixing any of the keywords (except '''All''') with '''-''' or '''!''' will negate the filter

{|style="background:#E6E6FA"
!align="left" width="150"| Filter
!align="left" width="1000"| Description
|-
|'''all''' / '''.''' || Filters all connected entities
|-
|-
|'''parented''' / '''parents''' / '''parent''' || Filters all entities that are connected by parenting
|-
|-
|'''constraints''' / '''constraint''' || Filters all entities that are connected by constraints
|-
|-
|'''wires''' / '''wire''' || Filters all entities that are connected by wiring
|-
|-
|Constraint Type - e.g '''weld''', '''axis''' || Filters all entities that are connected by a constraint of the given type
|-
}

The following functions get information about entities based on connections

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|E:getConnectedEntities() || [[Type-Array.png]] || Returns an '''array''' containing all entities directly or indirectly connected to ''E''
|-
|-
|E:getConnectedEntities(...) || [[Type-Array.png]] || Returns an '''array''' containing all entities directly or indirectly connected to ''E'' which has a connection type in the filter ''...''
|-
|-
|E:getConnectedEntities(R) || [[Type-Array.png]] || Returns an '''array''' containing all entities directly or indirectly connected to ''E'' which has a connection type in the filter ''R''
|-
|}
=== Constraint ===

The following functions get information about entities based on constraints

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|E:children() || [[Type-Array.png]] || Returns an '''array''' containing all the children of the entity - that is, every entity whose parent is this entity.
|-
|-
|E:getConstraints() || [[Type-Array.png]] || Returns an '''array''' with all entities directly or indirectly constrained to ''E'', except ''E'' itself.
|-
|E:hasConstraints() || [[Type-Number.png]] || Returns the number of the constraints ''E'' has
|-
|E:hasConstraints(S) || [[Type-Number.png]] || Returns the number of the constraints ''E'' has with the given constraint type (see the types list below)
|-
|E:isConstrained() || [[Type-Number.png]] || Returns 1 if ''E'' has constraints, 0 if not
|-
|E:isWeldedTo() || [[Type-Entity.png]] || Returns the first entity ''E'' was welded to
|-
|E:isWeldedTo(N) || [[Type-Entity.png]] || Returns the ''N''th entity ''E'' was welded to
|-
|E:isConstrainedTo() || [[Type-Entity.png]] || Returns the first entity ''E'' was constrained to
|-
|E:isConstrainedTo(N) || [[Type-Entity.png]] || Returns the ''N''th entity ''E'' was constrained to
|-
|E:isConstrainedTo(S) || [[Type-Entity.png]] || Returns the first entity ''E'' was constrained to with the given constraint type (see the types list below)
|-
|E:isConstrainedTo(S, N) || [[Type-Entity.png]] || Returns the ''N''th entity ''E'' was constrained to with the given constraint type (see the types list below)
|-
|E:parent() || [[Type-Entity.png]] || Returns the '''entity''' ''E'' is parented to.
|-
|E:parentBone() || [[Type-Bone.png]] || Returns the '''bone''' ''E'' is parented to.
|-
|}
{|style="background:#E6E6FA"
!align="center" width="110"| Constraint Types
|-
|AdvBallsocket
|-
|Axis
|-
|Ballsocket
|-
|Elastic
|-
|Hydraulic
|-
|Keepupright
|-
|Motor
|-
|Muscle
|-
|NoCollide
|-
|Pulley
|-
|Rope
|-
|Slider
|-
|Weld
|-
|Winch
|}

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

===Color===
'''Developed by:''' Jimlad

These commands allow E2 to find the color of an entity and change it. Changing color only works on entities you own.

Uses RGBA (Red, Green, Blue, Alpha) values, although when only RGB is specified, alpha will not be changed.

Note that color values have a range of 0 - 255, where (0,0,0,255) is black, and (255,255,255,255) is white.

Alpha is equivalent to opacity, where 0 is completely transparent and 255 is completely opaque.

{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|E:getColor() || [[Type-Vector.png]] || Returns the color of an entity as a vector (R,G,B)
|-
|E:getColor4() || [[Type-Vector4.png]] || Returns the color of an entity as a 4D vector (R,G,B,A)
|-
|E:getAlpha() || [[Type-Number.png]] || Returns the alpha of an entity
|-
|E:getMaterial() || [[Type-String.png]] || Returns the material of an entity
|-
|E:getSkin() || [[Type-Number.png]] || Gets ''E'''s current skin number.
|-
|E:getSkinCount() || [[Type-Number.png]] || Gets ''E'''s number of skins.
|-
|E:getBodygroups(N) || [[Type-Number.png]] || Gets the number of groups in the given GroupID.
|-
|E:setColor(N,N,N) || &nbsp; || Changes the RGB color of an entity (leaves alpha alone)
|-
|E:setColor(N,N,N,N) || &nbsp; || Changes the RGBA color of an entity
|-
|E:setColor(V) || &nbsp; || Changes the RGB color of an entity (leaves alpha alone), using a vector with values (R,G,B)
|-
|E:setColor(V,N) || &nbsp; || Changes the RGBA color of an entity, using a vector with values (R,G,B). The additional argument sets alpha
|-
|E:setColor(V4) || &nbsp; || Changes the RGBA color of an entity, using a 4D vector with values (R,G,B,A)
|-
|E:setAlpha(N) || &nbsp; || Changes the alpha of an entity
|-
|E:setMaterial(S) || &nbsp; || Sets the material of an entity. E:setMaterial("") to reset material
|-
|E:setSkin(N) || &nbsp; || Sets ''E'''s skin number.
|-
|E:setBodygroup(N,N) || &nbsp; || Sets ''E'''s bodygroup id and subid.
|-
|hsv2rgb(V) || [[Type-Vector.png]] || Converts ''V'' from the [http://en.wikipedia.org/wiki/HSV_color_space HSV color space] to the [http://en.wikipedia.org/wiki/RGB_color_space RGB color space]
|-
|hsv2rgb(N,N,N) || [[Type-Vector.png]] || Converts ''N,N,N'' from the [http://en.wikipedia.org/wiki/HSV_color_space HSV color space] to the [http://en.wikipedia.org/wiki/RGB_color_space RGB color space]
|-
|rgb2hsv(V) || [[Type-Vector.png]] || Converts ''V'' from the [http://en.wikipedia.org/wiki/RGB_color_space RGB color space] to the [http://en.wikipedia.org/wiki/HSV_color_space HSV color space]
|-
|hsl2rgb(V) || [[Type-Vector.png]] || Converts ''V'' from the [http://en.wikipedia.org/wiki/HSL_color_space HSL color space] to the [http://en.wikipedia.org/wiki/RGB_color_space RGB color space]
|-
|hsl2rgb(N,N,N) || [[Type-Vector.png]] || Converts ''N,N,N'' from the [http://en.wikipedia.org/wiki/HSL_color_space HSL color space] to the [http://en.wikipedia.org/wiki/RGB_color_space RGB color space]
|-
|rgb2digi(V,N) || [[Type-Number.png]] || Converts an RGB vector ''V'' to a number in digital screen format. ''N'' Specifies a mode, either 0, 2 or 3, corresponding to Digital Screen color modes.
|-
|rgb2digi(N,N<sub>2</sub>,N<sub>3</sub>,N<sub>4</sub>) || [[Type-Number.png]] || Converts the RGB color (''N'',''N<sub>2</sub>'',''N<sub>3</sub>'') to a number in digital screen format. ''N<sub>4</sub>'' Specifies a mode, either 0, 2 or 3, corresponding to Digital Screen color modes.
|}

==Advanced extensions==

===E2 Function System===
'''Developed by:''' Rusketh

This allows the user to create functions in their E2 code. Functions must be defined before they are used, which means they are typically at the top of the code. Functions are created at runtime so they should only be declaired once, additionally this also allows you overwrite existing custom functions as long as the return type is not changed. Existing predefined functions may not be overwritten or changed.

This example makes a function equivalent to the built-in entity(N) function.
It takes one parameter, which is a number called EntityID, and returns an entity.
Function names must start with a lowercase letter.

 function entity doSomething(EntityID) {
    return entity(EntityID)
 }

You can call it like any other function:

 print(doSomething(1))

If a function doesn't return anything, the return type should be "void" or can be left blank.

 function void notReturningAnything() {
    print("hi")
 }

If a parameter is not a number, then you need to specify its type using "ID:type", as in @persist/@inputs/@outputs directives.

 function vector doSomethingElse(Number, Vector:vector) {
    return Vector * Number
 }

Functions can also be defined as methods of another type. While inside the function body, the variable This is used to refer to the object on which this method is being called. The This variable does not obey usual scoping rules (see below).

 function void entity:forceToward(Pos:vector, Mul) {
    This:applyForce(Mul*(Pos-This:pos()))
 }

Functions will also run inside there own environment. See the 'E2 Variable Scopes' section for more information.

===Callable strings===
'''Developed by:''' Divran

This extension is a replacement for the idea of having functions as objects. Because making functions objects was such a massive undertaking, it was made possible to use strings instead.

The idea is to allow users to store references to functions in a table, or for use with callbacks, or other similar things.

Example use:
 function doSomething(Str:string) {
    print("hello, " + Str)
 }
 
 SomeString = "doSomething"
 SomeString("world")
will print "hello, world"

You can also retrieve returned values from functions. To do so, you must specify the type that the function returns. Example:
 function string doSomething() {
    return "hello, world"
 }
 
 Str = "doSomething"
 ReturnValue = Str()[string]
 print(ReturnValue) &#35;Will print "hello, world"

====Notable features====
This extension does not act the way you'd expect in a few situations. For example, let's say you made this function
 function table:doSomething(Index) {
    print(This[Index,number])
 }

How would you call this function? The way you call it is slightly strange, but necessary due to the way this works. Here's how to call it:
 Str = "doSomething"
 Str(table(1,2,3),2)) &#35; Will print '2'

Now, there is a slight issue with this. If you make two similar functions, like so:
 function table:doSomething(Index) {
    print(This[Index,number])
 }
 function doSomething(This:table,Index) {
    print(This[Index,number])
 }
If you do this, you will not be able to call the first of the two (table:doSomething(index)) because it will prioritize the second function.

I hope you find this useful!

===Entity Discovery===
'''Developed by:''' Gwahir, TomyLobo

Use these to find and filter entities.
The basic find functions will return how many entities were found but the actual entities are stored on the chip until they are accessed using find(), findResult(N), or findClosest(V)

There is a white list and a black list as well as functions for on the spot filtering and sorting.
White and black lists are always in effect and will be used automatically when you request a new list of entities.
Control of the lists is achieved through the find[Exclude, Allow, Include, Disallow][Player, Prop, Model, Class] functions.
Exclude/Allow controls the blacklist while Include/Disallow controls the whitelist.
If the same object is covered by both the whitelist and the blacklist, the blacklist takes priority.

In the case of names, classes and models, partial strings are acceptable.

Discovering entities is not cheap so suggested usage is to find what you're looking for and store it in a persitant variable to limit the number of queries you run.
To prevent overuse of these features, two console variables have been included, wire_exp2_entFindRate and wire_exp2_playerFindRate.  These are delays that control how often you can perform find queries. '''This means that you cannot run find functions every tick with runOnTick(1)!''' The ent variable is per chip, the player variable is for all chip owned by a specific player.

====Commands====
{|style="background:#E6E6FA"
!align="left" width="190"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|findUpdateRate() || [[Type-Number.png]] || Returns the minimum delay between entity find events on a chip
|-
|findPlayerUpdateRate() || [[Type-Number.png]] || Returns the minimum delay between entity find events per player
|-
|findCanQuery() || [[Type-Number.png]] || Returns 1 if find functions can be used, 0 otherwise.
|-
|findInSphere(V,N) || [[Type-Number.png]] || Finds entities in a sphere around V with a radius of N, returns the number found after filtering
|-
|findInCone(V,V,N,N) || [[Type-Number.png]] || Like findInSphere but with a [http://mathworld.wolfram.com/SphericalCone.html Spherical cone], arguments are for position, direction, length, and degrees.
|-
|findInBox(V,V) || [[Type-Number.png]] || Like findInSphere but with a globally aligned box, the arguments are the diagonal corners of the box
|-
|findByName(S) || [[Type-Number.png]] || Find all entities with the given name
|-
|findByModel(S) || [[Type-Number.png]] || Find all entities with the given model
|-
|findByClass(S) || [[Type-Number.png]] || Find all entities with the given class
|-
|findPlayerByName(S) || [[Type-Entity.png]] || Returns the player with the given name, this is an exception to the rule
|-
|findExcludeEntities(R) || &nbsp; || Exclude all entities from ''R'' from future finds
|-
|findExcludeEntity(E) || &nbsp; || Exclude ''E'' from future finds
|-
|findExcludePlayer(E) || &nbsp; || Exclude this player from future finds (put it on the entity blacklist)
|-
|findExcludePlayer(S) || &nbsp; || Exclude this player from future finds (put it on the entity blacklist)
|-
|findExcludePlayerProps(E) || &nbsp; || Exclude entities owned by this player from future finds
|-
|findExcludePlayerProps(S) || &nbsp; || Exclude entities owned by this player from future finds
|-
|findExcludeModel(S) || &nbsp; || Exclude entities with this model (or partial model name) from future finds
|-
|findExcludeClass(S) || &nbsp; || Exclude entities with this class (or partial class name) from future finds
|-
|findAllowEntities(R) || &nbsp; || Remove all entities from ''R'' from the blacklist
|-
|findAllowEntity(E) || &nbsp; || Remove ''E'' from the blacklist
|-
|findAllowPlayer(E) || &nbsp; || Remove this player from the entity blacklist
|-
|findAllowPlayer(S) || &nbsp; || Remove this player from the entity blacklist
|-
|findAllowPlayerProps(E) || &nbsp; || Remove entities owned by this player from the blacklist
|-
|findAllowPlayerProps(S) || &nbsp; || Remove entities owned by this player from the blacklist
|-
|findAllowModel(S) || &nbsp; || Remove entities with this model (or partial model name) from the blacklist
|-
|findAllowClass(S) || &nbsp; || Remove entities with this class (or partial class name) from the blacklist
|-
|findIncludeEntities(R) || &nbsp; || Include all entities from ''R'' in future finds, and remove others not in the whitelist
|-
|findIncludeEntity(E) || &nbsp; || Include ''E'' in future finds, and remove others not in the whitelist
|-
|findIncludePlayer(E) || &nbsp; || Include this player in future finds, and remove other entities not in the entity whitelist
|-
|findIncludePlayer(S) || &nbsp; || Include this player in future finds, and remove other entities not in the entity whitelist
|-
|findIncludePlayerProps(E) || &nbsp; || Include entities owned by this player from future finds, and remove others not in the whitelist
|-
|findIncludePlayerProps(S) || &nbsp; || Include entities owned by this player from future finds, and remove others not in the whitelist
|-
|findIncludeModel(S) || &nbsp; || Include entities with this model (or partial model name) in future finds, and remove others not in the whitelist
|-
|findIncludeClass(S) || &nbsp; || Include entities with this class (or partial class name) in future finds, and remove others not in the whitelist
|-
|findDisallowEntities(R) || &nbsp; || Remove all entities from ''R'' from the whitelist
|-
|findDisallowEntity(E) || &nbsp; || Remove ''E'' from the whitelist
|-
|findDisallowPlayer(E) || &nbsp; || Remove this player from the entity whitelist
|-
|findDisallowPlayer(S) || &nbsp; || Remove this player from the entity whitelist
|-
|findDisallowPlayerProps(E) || &nbsp; || Remove entities owned by this player from the whitelist
|-
|findDisallowPlayerProps(S) || &nbsp; || Remove entities owned by this player from the whitelist
|-
|findDisallowModel(S) || &nbsp; || Remove entities with this model (or partial model name) from the whitelist
|-
|findDisallowClass(S) || &nbsp; || Remove entities with this class (or partial class name) from the whitelist
|-
|findClearBlackList() || &nbsp; || Clear all entries from the entire blacklist
|-
|findClearBlackEntityList() || &nbsp; || Clear all entries from the entity blacklist
|-
|findClearBlackPlayerPropList() || &nbsp; || Clear all entries from the prop owner blacklist
|-
|findClearBlackModelList() || &nbsp; || Clear all entries from the model blacklist
|-
|findClearBlackClassList() || &nbsp; || Clear all entries from the class blacklist
|-
|findClearWhiteList() || &nbsp; || Clear all entries from the entire whitelist
|-
|findClearWhiteEntityList() || &nbsp; || Clear all entries from the player whitelist
|-
|findClearWhitePlayerPropList() || &nbsp; || Clear all entries from the prop owner whitelist
|-
|findClearWhiteModelList() || &nbsp; || Clear all entries from the model whitelist
|-
|findClearWhiteClassList() || &nbsp; || Clear all entries from the class whitelist
|-
|findResult(N) || [[Type-Entity.png]] || Returns the indexed entity from the previous find event (valid parameters are 1 to the number of entities found)
|-
|findClosest(V) || [[Type-Entity.png]] || Returns the closest entity to the given point from the previous find event
|-
|findToArray() || [[Type-Array.png]] || Formats the query as an array, R[Index,entity] to get an entity.
|-
|findToTable() || [[Type-Table.png]] || Formats the query as a table, T[Index,entity] to get an entity.
|-
|find() || [[Type-Entity.png]] || Equivalent to findResult(1)
|-
|findSortByDistance(V) || [[Type-Number.png]] || Sorts the entities from the last find event, index 1 is the closest to point V, returns the number of entities in the list
|-
|findClipToClass(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that are NOT of this class
|-
|findClipFromClass(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that are of this class
|-
|findClipToModel(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that do NOT have this model
|-
|findClipFromModel(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that do have this model
|-
|findClipToName(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that do NOT have this name
|-
|findClipFromName(S) || [[Type-Number.png]] || Filters the list of entities by removing all entities that do have this name
|-
|findClipToSphere(V,N) || [[Type-Number.png]] || Filters the list of entities by removing all entities NOT within the specified sphere (center, radius)
|-
|findClipFromSphere(V,N) || [[Type-Number.png]] || Filters the list of entities by removing all entities within the specified sphere (center, radius)
|-
|findClipToRegion(V,V) || [[Type-Number.png]] || Filters the list of entities by removing all entities NOT on the positive side of the defined plane. (Plane origin, vector perpendicular to the plane) You can define any convex hull using this.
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

===Built-In Ranger===
'''Developed by:''' ZeikJT

The built-in ranger is based on Erkle's original ranger. There are however some new functionalities that can be found in the commands below.
Keep in mind that if you want to apply an option you must set it before getting the ranger data. To make ranger settings (like filters, "ignore world", "hit water") persist, run rangerPersist(1).

This also introduces a new Variable type, the RD (defined as :ranger). It holds the data returned after a trace, you will need to use the trace data functions to retrieve useful data. These are to be used after you have done an actual trace.

I will add a simple example to showcase the syntax and functionality.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|'''Ranger Options''' || &nbsp; || To be used before an actual ranger trace
|-
|rangerPersist(N) || &nbsp; || Passing 0 (the default) resets all ranger flags and filters every execution and after calling ranger/rangerOffset. Passing anything else will make the flags and filters persist until they're changed again.
|-
|rangerReset() || &nbsp; || Resets all ranger flags and filters.
|-
|rangerFlags() || [[Type-String.png]] || Returns the ranger flags as a string.
|-
|rangerFlags(S) || &nbsp; || Sets the ranger flags. S can be any combination of I=ignore world, W=hit water, E=hit entities and Z=default to zero.
|-
|rangerHitWater(N) || &nbsp; || Default is 0, if any other value is given it will hit water
|-
|rangerHitEntities(N) || &nbsp; || Default is 1, if value is given as 0 it will ignore entities
|-
|rangerIgnoreWorld(N) || &nbsp; || Default is 0, if any other value is given it will ignore world
|-
|rangerDefaultZero(N) || &nbsp; || If given any value other than 0 it will default the distance data to zero when nothing is hit
|-
|rangerFilter(E) || &nbsp; || Feed entities you don't want the trace to hit
|-
|rangerFilter(R) || &nbsp; || Feed an array of entities you don't want the trace to hit
|-
|'''Ranger Tracing''' || &nbsp; || Gathers data, if options are declared prior to this they will be used
|-
|ranger(N) || [[Type-RangerData.png]] || You input max range, it returns ranger data
|-
|ranger(N,N,N) || [[Type-RangerData.png]] || Same as above with added inputs for X and Y skew
|-
|rangerAngle(N,N,N) || [[Type-RangerData.png]] || You input the distance, x-angle and y-angle (both in degrees) it returns ranger data
|-
|rangerOffset(V,V) || [[Type-RangerData.png]] || You input two vector points, it returns ranger data
|-
|rangerOffset(N,V,V) || [[Type-RangerData.png]] || You input the range, a position vector, and a direction vector and it returns ranger data
|-
|'''Ranger Hull Tracing''' || &nbsp; || Same as above, except the traces have a size. Unfortunately, the hulls cannot be rotated. (Made by Divran)
|-
|rangerHull(N,V) || [[Type-RangerData.png]] || Inputs: Distance, Hull BoxSize
|-
|rangerHull(N,V,V) || [[Type-RangerData.png]] || Input: Distance, Hull MinSize, Hull MaxSize
|-
|rangerHull(N,N,N,V) || [[Type-RangerData.png]] || Inputs: Distance, X Skew, Y Skew, Hull BoxSize
|-
|rangerHull(N,N,N,V,V) || [[Type-RangerData.png]] || Inputs: Distance, X Skew, Y Skew, Hull MinSize, Hull MaxSize
|-
|rangerHullAngle(N,N,N,V) || [[Type-RangerData.png]] || Inputs: Distance, X Angle, Y Angle, Hull BoxSize
|-
|rangerHullAngle(N,N,N,V,V) || [[Type-RangerData.png]] || Inputs: Distance, X Angle, Y Angle, Hull MinSize, Hull MaxSize
|-
|rangerOffsetHull(V,V,V) || [[Type-RangerData.png]] || Inputs: StartPos, EndPos, Hull BoxSize
|-
|rangerOffsetHull(V,V,V,V) || [[Type-RangerData.png]] || Inputs: StartPos, EndPos, Hull MinSize, Hull MaxSize
|-
|rangerOffsetHull(N,V,V,V) || [[Type-RangerData.png]] || Inputs: Distance, StartPos, Direction, Hull BoxSize
|-
|rangerOffsetHull(N,V,V,V,V) || [[Type-RangerData.png]] || Inputs: Distance, StartPos, Direction, Hull MinSize, Hull MaxSize
|-
|'''Ranger Data Retrieval''' || &nbsp; || Accesses data stored in an RD container
|-
|RD:distance() || [[Type-Number.png]] || Outputs the distance from the rangerdata input, else depends on rangerDefault
|-
|RD:position() || [[Type-Vector.png]] || Outputs the position of the input ranger data trace IF it hit anything, else returns (0,0,0)
|-
|RD:entity() || [[Type-Entity.png]] || Returns the entity of the input ranger data trace IF it hit an entity, else returns nil
|-
|RD:hit() || [[Type-Number.png]] || Returns 1 if the input ranger data hit anything and 0 if it didn't
|-
|RD:hitNormal() || [[Type-Vector.png]] || Outputs a normalized vector perpendicular to the surface the ranger is pointed at.
|-
|RD:pos() || [[Type-Vector.png]] || Returns the hit position. The difference between this function and RD:position() is that if you start the trace inside a world brush, RD:position() will return the position at which the trace EXITS the world. RD:pos(), however, will continue on and return the hit position outside the wall you started the trace in.
|-
|RD:fraction() || [[Type-Number.png]] || Returns a number between 0-1 which represents the percentage of the distance between the start & hit position of the trace. StartPos + (EndPos-StartPos):normalized() * RD:fraction() * (EndPos-StartPos):Length() is equal to RD:pos()
|-
|RD:hitWorld() || [[Type-Number.png]] || Returns 1 if the trace hit the world, else 0.
|-
|RD:hitSky() || [[Type-Number.png]] || Returns 1 if the trace hit the sky, else 0.
|-
|RD:positionLeftSolid() || [[Type-Vector.png]] || Returns the position at which the trace left a world brush, if it was started inside a world brush. Else return the trace's Start Position.
|-
|RD:fractionLeftSolid() || [[Type-Number.png]] || Same as RD:fraction() except it represents the distance between the start position and the LeftSolid position.
|-
|RD:startSolid() || [[Type-Number.png]] || Returns 1 if the trace was started inside a world brush, else 0.
|-
|RD:matType() || [[Type-String.png]] || Returns the material type (ie "wood, metal, dirt, flesh", etc)
|-
|RD:hitGroup() || [[Type-String.png]] || Returns the hit group (ie "chest, face, left arm, right leg", etc)
|-
|RD:toTable() || [[Type-Table.png]] || Converts the trace data into an E2-style table and returns it. Remember that this returns the raw data, so for matType and hitGroup, it is recommend that you use the functions instead of this table.
|-
|}

===Sound Playback===
'''Developed by:''' ZeikJT

Allows Expression 2 to play sounds. NEW: Expression2 Now has a Sound Browser, Use it instead!

The Duration is in seconds. If the sound is meant to be looped, set the duration to zero. If a sound is not designed to be looped (i.e: actor talking), it won't loop. The path must contain slashes '/' and not backslashes '\'. The soundPlay functions can optionally play from an entity that you own.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|(E:)soundPlay(N,N,S) || &nbsp; || soundPlay(int Index, int Duration, string Path to File)
|-
|(E:)soundPlay(S,N,S) || &nbsp; || soundPlay(string Index, int Duration, string Path to File)
|-
|(E:)soundPlay(N,N,S,N) || &nbsp; || soundPlay(int Index, int Duration, string Path to File, int FadeTime)
|-
|(E:)soundPlay(S,N,S,N) || &nbsp; || soundPlay(string Index, int Duration, string Path to File, int FadeTime)
|-
|soundStop(N) || &nbsp; || Stops the sound stored at the integer index and removes the entry
|-
|soundStop(N,N) || &nbsp; || Fades the sound stored at the first input's integer index in the second input's amount of seconds and removes the entry
|-
|soundStop(S) || &nbsp; || Stops the sound stored at the string index and removes the entry
|-
|soundStop(S,N) || &nbsp; || Fades the sound stored at the string index in the integer input's amount of seconds and removes the entry
|-
|soundPitch(N,N) || &nbsp; || soundPitch(integer Index, integer Pitch) Default Pitch is 100, max is 255. Pitch is scaled linearly (like frequency), rather than by octave
|-
|soundPitch(S,N) || &nbsp; || Same as above but takes a string index instead of an integer index
|-
|soundVolume(N,N) || &nbsp; || soundVolume(integer Index, Volume), where Volume is a number between 0 and 1. Default Volume is 1
|-
|soundVolume(S,N) || &nbsp; || Same as above but takes a string index instead of an integer index
|-
|soundPurge() || &nbsp; || Clears the sound table and stops all sounds
|-
|soundDuration(S) || [[Type-Number.png]] || soundDuration(string Path to File) Returns the duration of the sound. Note: If the server hasn't got the file it returns 60
|-
|}

===NPC control===
'''Developed by:''' Bobsymalone

These functions allow you to control NPCs.
You can create secondary AI systems responding to wire by telling NPCs how to feel about certain things, where to go, etc. You can also equip them with weapons.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|E:npcStop() || &nbsp; || Stops any anything the NPC is doing, including things it decided to do by itself
|-
|E:npcGoWalk(V) || &nbsp; || Tells the NPC to walk to position V
|-
|E:npcGoRun(V) || &nbsp; || Tells the NPC to run to position V
|-
|E:npcFace(V) || &nbsp; || This will rotate the NPC to face position V. This is purely aesthetic and can't be used to aim their weapon.
|-
|E:npcAttack() || &nbsp; ||  Tells the NPC to use their melee attack.
|-
|E:npcShoot() || &nbsp; ||  Tells the NPC to shoot their gun
|-
|E:npcGiveWeapon() || &nbsp; ||  Gives the NPC an SMG
|-
|E:npcGiveWeapon(S) || &nbsp; ||  Gives the NPC a weapon. Example: E:npcGiveWeapon("pistol"). Other arguments include "ar2", "crowbar", "357", "shotgun", "crossbow", "rpg", "frag", etc. Other such as the bugbait or slam may be buggy.
|-
|E:npcSetTarget(E) || &nbsp; || Sets the npcs current target.
|-
|E:npcGetTarget() || [[Type-Entity.png]] || Returns what the npc is currently targeting.
|-
|E:npcRelationship(E,S,N) || &nbsp; || Will set the NPC's relationship to the specified entity to the S input, priority N. Priority is any number between 0 and 999. The relationship string can be either "like" "neutral" "hate" or "fear". Same goes for all other relationship functions.
|-
|E:npcRelationship(S,S,N) || &nbsp; ||  Same as above, but sets relationship to an entire class specified by the first string. Example: "npc_manhack", "prop_physics".
|-
|E:npcRelationshipByOwner(E,S,N) || [[Type-Number.png]] ||  Sets the NPC's relationship to all currently existing NPCs owned by player E. Returns number of entities added to relationships.
|-
|E:npcDisp(E) || [[Type-String.png]] ||  Returns the NPC's relationship to entity E.
|-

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

===GLON===
'''Developed by:''' E2 extension by TomyLobo, anti-hack by !cake

This extension allows you to serialize (=turn into a string) an array or table of values. Unsupported element types are:
* Wirelink (this is deliberate, to stop you hacking other people's wirelinks)
* Bone
* some entity types (Vehicle, NPC, Weapon)
* ranger data if the ranger was pointed at one of the entity types mentioned previously.

NOTE
glon was removed in gmod 13. While this extension will remain available in E2, it won't work unless the server owner manually reinstalls glon. Use [[#vON|vON]] instead.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|glonEncode(R) || [[Type-String.png]] || Encodes ''R'' into a string, using [https://www.maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/indexa16f.html GLON].
|-
|glonEncode(T) || [[Type-String.png]] || Encodes ''T'' into a string, using GLON.
|-
|glonDecode(S) || [[Type-Array.png]] || Decodes ''S'' into an array, using[GLON.
|-
|glonDecodeTable(S) || [[Type-Table.png]] || Decodes ''S'' into a table, using GLON.
|}

vON
'''Developed by:''' E2 extension by Divran, vON by Vercas, anti-hack by !cake

This extension is a replacement for glon in gmod 13. It does the exact same thing.

====Commands====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|vonEncode(R) || [[Type-String.png]] || Encodes ''R'' into a string, using [[vON]].
|-
|vonEncode(T) || [[Type-String.png]] || Encodes ''T'' into a string, using [[vON]].
|-
|vonDecode(S) || [[Type-Array.png]] || Decodes ''S'' into an array, using [[vON]].
|-
|vonDecodeTable(S) || [[Type-Table.png]] || Decodes ''S'' into a table, using [[vON]].
|}

===3D Holograms===
'''Developed by:''' McLovin & ZeikJT

Adds the ability to project 3D objects. These objects can't be interacted with like most props; the only way to manipulate them is to use these functions.

When using the holoCreate function, bear in mind that there is a delay associated with spawning holograms to avoid lagging servers. Avoid using holoCreate every execution. In general you should only ever use the holoCreate function once for each hologram in your code, for example by using the first() condition. Use the other functions like holoPos to update them thereafter.

Note that except for ''wire_holograms_display_owners'', ''wire_holograms_block_client'' and ''wire_holograms_unblock_client'' all other console commands are useable by '''admins only'''!

====Console Variables====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|wire_holograms_display_owners || &nbsp; || Shows the owner of each hologram.
|-
|wire_holograms_block_client || &nbsp; || Hide all holograms spawned by the specified player from the display_owners list.
|-
|wire_holograms_unblock_client || &nbsp; || Un-hide/show all holograms spawned by the specified player on the display_owners list.
|-
|wire_holograms_remove_all || &nbsp; || Removes all holograms on the map
|-
|wire_holograms_block || &nbsp; || Input a name (or part of a name) to prevent a player from spawning holograms
|-
|wire_holograms_unblock || &nbsp; || Input a name (or part of a name) to allow a player to spawn holograms again
|-
|wire_holograms_block_id || &nbsp; || Input a SteamID to prevent a player from spawning holograms
|-
|wire_holograms_unblock_id || &nbsp; || Input a SteamID to allow a player to spawn holograms again
|-
|wire_holograms_max || &nbsp; || Defines the maximum number of hologams a player can have at once
|-
|wire_holograms_size_max || &nbsp; || Defines the maximum size of holograms according to the holoScale function
|}

====Commands====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|holoEntity(N) || [[Type-Entity.png]] || Returns the entity corresponding to the hologram given by the specified index.
|-
|holoIndex(E) || [[Type-Number.png]] || Returns the index of the given hologram entity.
|-
|holoCanCreate() || [[Type-Number.png]] || Returns 1 when holoCreate() will successfully create a new hologram until the Max limit is reached<br>Replaces holoRemainingSpawns()
|-
|holoRemainingSpawns() || [[Type-Number.png]] || Returns how many more holos you can create.
|-
|holoCreate(N,V,V,A,V) || [[Type-Entity.png]] || Index, Position, Scale, Angle, Color (RGB)<br>Creates a new hologram entity
|-
|holoCreate(N,V,V,A) || [[Type-Entity.png]] || Index, Position, Scale, Angle<br>Creates a new hologram entity
|-
|holoCreate(N,V,V) || [[Type-Entity.png]] || Index, Position, Scale<br>Creates a new hologram entity
|-
|holoCreate(N,V) || [[Type-Entity.png]] || Index, Position<br>Creates a new hologram entity
|-
|holoCreate(N) || [[Type-Entity.png]] || Index<br>Creates a new hologram entity
|-
|holoDelete(N) || &nbsp; || Index<br>Removes the hologram with the specified index
|-
|holoDeleteAll() || &nbsp; || Removes all holograms of the owner
|-
|holoScale(N,V) || &nbsp; || Index, Scale<br>Scales a hologram by a scale factor in each direction given by a vector
|-
|holoScale(N) || [[Type-Vector.png]] || Index<br>Returns the scale of the given hologram
|-
|holoScaleUnits(N,V) || &nbsp; || Index, Scale<br>Scales a hologram in each direction according to Garry's Mod units, given by a vector
|-
|holoScaleUnits(N) || [[Type-Vector.png]] || Index<br>Returns the scale of the given hologram
|-
|holoPos(N,V) || &nbsp; || Index, Position<br>Sets the position of a hologram
|-
|holoColor(N,V,N) || &nbsp; || Index, Color, Alpha<br>Changes the color and alpha of a hologram
|-
|holoColor(N,V) || &nbsp; || Index, Color<br>Changes the color of a hologram
|-
|holoAlpha(N,N) || &nbsp; || Index, Alpha<br>Changes the alpha of a hologram
|-
|holoShadow(N,N) || &nbsp; || Index, Shadow<br>Set to 0 to remove a hologram's shadow, 1 to display shadow
|-
|holoAng(N,A) || &nbsp; || Index, Angle<br>Sets the angles of a hologram
|-
|holoModel(N,S,N) || &nbsp; || Index, Model, Skin<br>Changes the model of a hologram (see the model list below) as well as the skin number
|-
|holoModel(N,S) || &nbsp; || Index, Model<br>Changes the model of a hologram (see the model list below)
|-
|<s>holoModelAny(N,S)</s> || &nbsp; || <s>Index, Model</s><br> Use holoModel(N,S) with UWSVN installed and wire_holograms_modelany set to 1 (default 0)
|-
|holoSkin(N,N) || &nbsp; || Index, Skin<br>Changes the skin of a hologram
|-
|holoMaterial(N,S) || &nbsp; || Index, Material<br>Changes the material of a hologram
|-
|holoBodygroup(N,N,N) || &nbsp; || Index, GroupID, SubID<br>Sets the bodygroup of hologram
|-
|holoBodygroups(N,N) || [[Type-Number.png]] || Index, SubID<br>Returns how many groups are in the given SubID.
|-
|holoDisableShading(N,N) || &nbsp; || Index, Shading<br>A value of 1 disables all shading on the hologram. The hologram will be entirely the same colour regardless of lighting conditions.
|-
|holoRenderFX(N,N) || &nbsp; || Index, Render FX &#35;<br>Changes the RenderFX for a hologram
|-
|holoParent(N,N) || &nbsp; || Index (current Holo), Index (Holo being parented to)<br>Attaches a hologram to another hologram
|-
|holoParent(N,E) || &nbsp; || Index, Entity<br>Attaches a hologram to an entity
|-
|holoParentAttachment(N,E,S) || &nbsp; || Index, Entity, AttachmentID<br>Attaches a hologram to an attachmentID on an entity
|-
|holoUnparent(N) || &nbsp; || Index<br>Removes any parenting associations from a hologram
|-
|holoClipEnabled(N,N) || &nbsp; || Index, Enabled.<br> Enables / disables clipping for a hologram
|-
|holoClipEnabled(N,N,N) || &nbsp; || Holo Index, Clip Index, Enabled.<br> Enables / disables clipping for a hologram. Clip index is for use with multiple clipping planes
|-
|holoClip(N,V,V,N) || &nbsp; || Index, Position, Direction, isGlobal.<br>Defines where a hologram is clipped. isGlobal to choose between local and world vectors
|-
|holoClip(N,N,V,V,N) || &nbsp; || Holo Index, Clip Index, Position, Direction, isGlobal.<br>Defines where a hologram is clipped. isGlobal to choose between local and world vectors. Clip index is for use with multiple clipping planes
|-
|holoClipsAvailable() || [[Type-Number.png]] || Returns the maximum number of clipping planes allowed per hologram
|-
|holoVisible(N,E,N) || &nbsp; || Index, Entity, Number Visible. <br> Enables / disables hologram N's visibility to E.
|-
|holoVisible(N,R,N) || &nbsp; || Index, Array, Number Visible. <br> Enables / disables hologram N's visibility to all players in R.
|-
|}

===File Functions===
'''Developed by:''' McLovin

The file functions are used to write text to files, stream files from client to server, and edit files.

'''Important:''' All the filenames must end in *.txt!<br />

Files are loaded from the "garrysmod/data/e2files" folder.

You can also load files from one of these other folders by prefixing the file name with ">special-folder-name/" (without quotes).
* e1shared = garrysmod/data/ExpressionGate/e2shared
* e2shared = garrysmod/data/Expression2/e2shared
* cpushared = garrysmod/data/CPUChip/e2shared
* gpushared = garrysmod/data/GPUChip/e2shared

''As of 25/10/2010, this is a new system for file access. If you have not updated Wiremod very recently, update it to use these new functions.''

'''Warning:''' Double quotation marks (") are replaced with single quotation marks (') in uploaded files. This is not intended behavior.

fileWrite() and fileAppend() actions have a 200ms cooldown.

Files cannot contain a null byte (0x00). Binary files lacking a null byte can be loaded and parsed, but there are no functions to assist with that in E2.

====Commands====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|fileLoad(S) || &nbsp; || Loads the file from the client and sends it to server (You must wait at least 10 seconds before uploading to server and there is a file size limit - see fileMaxSize).
|-
|fileCanLoad() || [[Type-Number.png]] || Returns whether a file can be uploaded right now.
|-
|fileLoaded() || [[Type-Number.png]] || Returns whether a file has been uploaded and can now be read.
|-
|fileLoading() || [[Type-Number.png]] || Returns whether a file is currently uploading.
|-
|fileStatus() || [[Type-Number.png]] || Returns the status of the upload in progress. Returns one of _FILE_UNKNOWN, _FILE_OK, _FILE_TIMEOUT, _FILE_404 or _FILE_TRANSFER_ERROR.
|-
|fileName() || [[Type-String.png]] || Returns the name of the last uploaded file, or an empty string if there is no currently uploaded file.
|-
|fileRead() || [[Type-String.png]] || Returns the contents of the last uploaded file, or an empty string if there is no currently uploaded file.
|-
|fileMaxSize() || [[Type-Number.png]] || Returns the maximum file size that can be uploaded or downloaded. Default is 100 KiB.
|-
|fileCanWrite() || [[Type-Number.png]] || Returns whether a file can be written or appended right now.
|-
|fileWrite(S,S) || &nbsp; || First argument is filename, second is content. Sends a file to the client and saves it.
|-
|fileAppend(S,S) || &nbsp; || First argument is filename, second is content. Sends the data to the client, and adds it to the end of an existing file.
|-
|runOnFile(N) || &nbsp; || Specifies whether the E2 will run when a file finishes uploading.
|-
|fileClk() || [[Type-Number.png]] || Returns whether the E2 is running because a file finished uploading.
|-
|fileClk(S) || [[Type-Number.png]] || Returns whether the E2 is running because the specified file finished uploading.
|-
|}

===HTTP Functions===
'''Developed by:''' McLovin

The HTTP functions are used to recieve data through HTTP. Only one request can be made at a time and a delay between requests is also in place to stop spamming of functions. The HTTP functions can be increadibly useful when used with an online http api. For a list of online apis visit [http://www.programmableweb.com/apis here.]

====Console Variables====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Default
!align="left" width="1000"| Description
|-
|wire_expression2_http_delay || 3 || Allows you to set the delay between the last request and the new one, in seconds.
|-
|wire_expression2_http_timeout || 15 || Allows you to set the time until a connection times out.
|}
====Commands====
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|httpRequest(S) || &nbsp; || Starts a new request.
|-
|httpCanRequest() || [[Type-Number.png]] || Returns whether you can make a new request (delay has been met or previous request timed out).
|-
|httpData() || [[Type-String.png]] || Returns the data received from the last request.
|-
|httpRequestUrl() || [[Type-String.png]] || Returns the url of the last request.
|-
|httpUrlEncode(S) || [[Type-String.png]] || Returns formatted string to be placed in the url.
|-
|httpUrlDecode(S) || [[Type-String.png]] || Returns decoded url data.
|-
|runOnHTTP(N) || &nbsp; || Sets whether to run the expression when a request finishes.
|-
|httpClk() || [[Type-Number.png]] || Returns whether the execution was run because of a completed request.
|}

===Bitwise===
'''Developed by:''' asiekierka, TomyLobo (made xor), and Divran (added operators)

Bitwise is carried out at a binary level. The individual bits of a number have operations taken against them. Wikipedia has a good explanation of each function: [http://en.wikipedia.org/wiki/Bitwise_operation http://en.wikipedia.org/wiki/Bitwise_operation]

Tip: You can also use N:toString(2) and S:toNumber(2) to perform bitwise manipulation using the string functions.
{|style="background:#E6E6FA"
!align="left" width="150"| Function
!align="left" width="60"| Returns
!align="left" width="1000"| Description
|-
|bOr(N,N) || [[Type-Number.png]] || Performs bitwise OR against the two numbers (Operator: N <nowiki>||</nowiki> N)
|-
|bAnd(N,N) || [[Type-Number.png]] || Performs bitwise AND against the two numbers (Operator: N && N)
|-
|bXor(N,N) || [[Type-Number.png]] || Performs bitwise XOR against the two numbers (Operator: N ^^ N)
|-
|bShl(N,N) || [[Type-Number.png]] || Performs bitwise shift left on the first number by the amount of the second (Operator: N << N)
|-
|bShr(N,N) || [[Type-Number.png]] || Performs bitwise shift right on the first number by the amount of the second (Operator: N >> N)
|-
|bNot(N) || [[Type-Number.png]] || Performs a binary Not (Operator: Doesn't have one)
|-
|bNot(N,N) || [[Type-Number.png]] || Performs a binary Not. The second argument is the length of the number you wish to perform Not on in bits. (Operator: Doesn't have one)
|}

===E2 Variable Scopes===
'''Developed by:''' Rusketh

Variables in E2 can now be assigned to scopes, unlike previous versions of E2 where all variables were global.

A global variable is one that can be accessed from every point inside the E2 code, unlike local variables which can only be accessed from inside the block they are declared.

When your E2 code starts to get complex, local variables are a useful way to insure that only one block of code has access to its own set of variables. This prevents scripting errors when one block of code inadvertently modifies variables used by another block of code.

All variables defined as either an Input, an Output or a Peristant variable will always be in the global scope. Custom functions will run inside their own environment meaning they only have access to global variables and variables defined inside their own scopes.

====Example====
 Variable = vec(20,30,40) &#35;This is a Global variable
  
 if ( Variable ) {
        local Variable = "Test" #This is a local variable
 }

===Include directive===

'''Developed by:''' Divran, Rusketh

This extension allows you to split up an E2 into several files and then include the code in those files in your main E2, which can help keep things more organized when your expressions gets more complex.

{|style="background:#E6E6FA"
!align="left" width="200"| Syntax
!align="left" width="300"| Example
!align="left" width="1250"| Description
|-
| &#35;include "" || &#35;include "myincludes/file" || The include line will be the location where the referenced E2 will be executed. <br/> Note that .txt is omitted.
|}

Apart from global variables, everything in the included E2 is run in their own environment. Also, all of the directives, except for name and model, is merged with the main E2.

Remember to ''always'' use include inside an "if (first())" (or similar) statement.

When reading an E2 that uses the include directive, you get the option to download just the main E2 or everything. Keep in mind that if you want to update the E2, you have to save the expressions in the same location as where the E2 expects to find them. If you don't do this, you will get a file not found error.

Due to the nature of the include directive, it can only take a constant string, and not a variable.

====Example====
main.txt:
<code>
 @name Include e2 main
 
 #include "lib/functions"
 
 includedFunction();
</code>

lib/functions.txt:
<code>
 @name Include e2 example

 function includedFunction(){
    print("Hello includes!")
 }
</code>

==See Also==
*[https://www.maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index0548-2.html Expression 2 Guide]
*[https://web.archive.org/web/20160521002143/http://www.wiremod.com/forum/expression-2-discussion-help/11698-e2-highlighting-notepad.html Expression 2 syntax higlighting for Notepad++]
*[https://web.archive.org/web/20130313203732/http://www.wiremod.com/forum/expression-1-2/19467-e2edit-write-e2-anywhere.html E2Edit, a stand alone expression 2 editor. By itsbth]

==Credits==
I would like to extend thanks to all of the following people who have made contributions to Expression 2 in one way or another, making it into what it is today.

'''Shandolum, ZeikJT, Jimlad, Beer, Magos Mechanicus, Gwahir, chinoto, pl0x, Turck3, Ph3wl, Hunter234564, Fishface60, GUN, Bobsymalone, TomyLobo, Tolyzor, Jeremydeath, I am McLovin, Fizyk, Divran, Nebual, Rusketh'''

And of course all you others out there who use it, provide constructive feedback or help others become familiar with it!

Thank you! // Syranide

''P.S. I'm sorry if I forgot to mention someone!''
