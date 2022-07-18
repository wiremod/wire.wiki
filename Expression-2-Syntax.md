Expression 2's syntax will take some time to get used to. It has similar syntax to [Typescript](https://www.typescriptlang.org), but blends elements from other languages like C. Expression 2 is it's own custom language.

In Expression 2 conditionals, numbers are considered false if they equal 0. Otherwise, they are considered true.
Functions and methods which conceptually return "true" or "false" return 1 and 0 respectively. 

## Table of Contents
* [Variables](#Variables)
* [Scopes](#Scopes)
* [Loops (new)](#Loops)
* [Preprocessor](#Preprocessor)
* [Functions (new)](#Functions)
* [Include](#Include)
* [Exception Handling (new)](#exception-handling-new)
* [Operators](#Operators)
* [Advanced Syntax](#Advanced-Syntax)

## Variables
### Casing
In Expression 2, all variables must start with a capital letter.
```golo
variable = 5 # COMPILE ERROR! Must begin with a capital letter
Variable = "test" # VALID
```
### Types
There are 4 "base" types in E2. These are:
* ``number`` - The number type. This also represents truthiness, **a "truthy" number being anything but 0**.
* ``string`` - A simple string delimited by "". They can be multiline.
* ``table`` - A typed table that can have arbitrary string and number keys. Essentially a ``Dictionary`` in most other languages.
* ``array`` - A sequential list of items. Cannot contain other arrays or tables. Essentially a ``Vector`` or ``List`` in most other languages.

There are other types, but they are not essential for all uses (e.g. ``vector``)
Unlike dynamic programming languages, E2 is typed, so you cannot set variables to different types.

```golo
# COMPILE ERROR!
Variable = 55
Variable = "Fifty Five"

# VALID
MyList = array(1, 2, 3, 4)
MyList = array(5, 6, 7, 8)
```
### ``local``
You may define variables with the ``local`` keyword before it, like so:
```golo
if (1) {
    local MyVar = 55
}
print(MyVar) # COMPILE ERROR! MyVar is only available inside the 'if' scope
```

``local`` keeps the variable inside of the scope it is located in.  
For more about scopes, read the next section.


## Scopes
Scopes are what limit variables to exist only in a block of code (often delimited by curly braces ``{ <CODE_HERE> }``)
``@persist``, ``@inputs`` and ``@outputs`` variables are global and can be accessed anywhere.

### If Statement
An ``if`` statement allows you to only run a block of code if a condition is met (variable passed is not 0)
```ts
if (1) {
    print("This will run")
}
```

### ``elseif``
You can use ``elseif`` to chain conditions.
```ts
if (0) {
    ...
} elseif (2) {
    print("This will run since (0) does not meet conditions and (2) does.")
}
```
### ``else``
To handle no conditions being met, use ``else``.
```ts
if (0) {
    print("This will not run since (0) is not truthy")
} else {
    print("This will always run")
}
```

## Loops
Loops are what allow your code to do something for various values, without manually hard-coding the behavior.  
There are many ways to loop something in Expression 2.

### Traditional ``for`` range loop.
This will call the code 5 times (1 - 5 inclusive) with an optional (step) parameter being the third number
```golo
for (I = 1, 5, 1) {
    ...
}
```

### Traditional ``while`` loop
This will call the code in the block while the condition is met.
```golo
while (perf(80)) {
    ...
}
```

### ``do while`` loop ([new](https://github.com/wiremod/wire/pull/2193))
This loop is the same as a while loop, except it will run once, before then checking if the condition is met at the end, to exit the loop.
```golo
do {
    ...
} while (perf(80))
```

### Loop through an array with ``foreach``
You can loop through all the values of an array/table with foreach.
```golo
foreach(K, V:entity = findToArray()) {
    ...
}
```

### Loop through table with string keys
You often will / should annotate the type of the keys to iterate through a table.  
By default foreach on a table will iterate string keys. So if you want to iterate numbers, annotate with ``:number``
```golo
foreach(K:string, V:number = MyTable) {
    ...
}
```

### ``break`` the loop
You can use the ``break`` keyword to exit a for loop prematurely.
```golo
foreach(K, Ply:entity = players()) {
    if (Ply:distance(entity()) < 400) {
        break
    }
    # Haven't found a player closer than 400 units yet
}
```
### Skip an element
You can use ``continue`` to skip 'loop' execution of a for loop.
```golo
for (I = 1, 5) {
    if (I % 2 == 0) {continue} # Skip even numbers (You should use the for loop step parameter instead, though).
}
```

## Preprocessor
Expression 2 has a [preprocessor](https://en.wikipedia.org/wiki/Preprocessor) that allows you to write comments, and tell if functions from E2 Extensions exist at compile time to avoid errors.

### Comments
You can write single line comments. (Everything after a # will not run code)
```golo
print("Hello World!") # Prints out "Hello world"!
```

And multiline comments (everything inside #[<HERE>]# will not be run)
```golo
#[
    My hello world E2
]#
print("Hello World")
```

### Directives
Directives are what explain what should be changed about the E2 at compile time.  
They are in this format:
```golo
@<NAME> <ARGS>

# Where <ARGS> is usually a whitespace delimited list of variables and their types. Like so:
@persist A:number B:string [C D E]:entity
```

[**Read what each one does here**](Expression-2-Directives)

### Checking if E2 functions exist
You can use ``#ifdef``, ``#ifndef``, and ``#else`` preprocessor commands to define what code to run in case a function exists, or does not exist.  
```golo
#ifdef propSpawn(svan)
   print("You have propcore!")
#else
    error("This E2 requires propcore!")
#endif
```
or
```golo
#ifndef print(...)
    error("E2 is broken..")
#endif
```

## Functions
Functions are ways to organize your code-flow.

### Basic function (No parameters, return value or meta-type)
```ts
function helloWorld() {
    print("Hello world!")
}
helloWorld()
```

### Parameters
* Note parameters are by default numbers, unless you give a type like ``<NAME>:<TYPE>``

```ts
function hello(Text: string) {
    print("Hello ", Text)
}
hello("World!")
```

### Variadic Parameters ([new](https://github.com/wiremod/wire/pull/2344))
You can use variadic parameters to be able to call functions as if wrapped by a table() or array() function.  
```ts
local MSG_PREFIX = array(vec(0, 172, 0), "[neat] ", vec(255))

function void printMessage(...Args:array) {
	printColor(MSG_PREFIX:add(Args))
}

printMessage("Cool! Here's a number: ", randint(1, 27), ".")
```

### Meta-Functions
Prints hello with the name of the entity
The value from the <TYPE>: type is stored in a variable named "This".
```ts
function entity:hello() {
    print("Hello", This:name())
}
```
Call them like so:
```ts
entity():hello()
```

### Returns
You can return a value from your functions using the ``return`` keyword.  
Note you need to explicitly say the type the function will return (Note the "number" between "function" and the function name (multiply))
```ts
function number multiply(X, Y:number) {
   return X * Y
}
```

## String Calls
You can call functions dynamically with string calls.  
This is basically E2's version of delegates/lambdas until lambdas are implemented, and should be avoided at all costs as they are expensive and hacky.

```golo
local F = "print"
F("Hello world!") # Same as print("Hello world!")

local X = "health"
local OwnerHealth = X(owner())[number] # Same as owner():health()
```

## Include

The ``#include`` syntax is similar to ``#include`` in C and C++. 

Given a file, it will run the E2 code in that file at the ``#include``.  
Note, since E2 runs the whole chip every execution, this should also be placed inside of an ``if (first())`` statement.

**Note, despite looking like a preprocessor command, this has nothing to do with the preprocessor. It is parsed like a normal statement.**

### Example
```golo
# main.txt
if (first()) {
    #include "mylibs/hololib" # <- leave .txt omitted

    # Now you can use functions and global variables from the "hololib" file.
    doStuff()
}

# mylibs/hololib.txt
function doStuff() {
    print("Hello world!")
}
```


## Exception Handling ([new](https://github.com/wiremod/wire/pull/2174))
Expression 2 does not often throw errors, instead, by default, it will often silently fail and return a default value on function calls. If you turn on ``@strict``, these will be thrown as proper runtime errors. To handle these, you need to use try & catch.

```golo
try { # < -- If an error occurs in this block, it will exit the block and call the catch {} block, passing the error message string.
    error("Unexpected error")
} catch(E) { # < -- Can rename E to anything. It just stores the error message.
    assert(E == "Unexpected error")
}
```

This statement allows you to catch runtime errors and handle them. Note this does NOT cover internal lua errors caused by E2 Extensions erroring.

## Operators

|  Syntax                 | Example                               | Description                                                   |
| ----------------------- | ------------------------------------- | ------------------------------------------------------------- |
|  ``<CONDITION> ? <VALUE_A> : <VALUE_B>``                  | ```1 ? "Pick me!" : "I won't be picked"``` | Evaluates the <CONDITION> and either returns <VALUE_A> if it was true, or <VALUE_B> otherwise. |
|  ``<VALUE_A> ?: <VALUE_B>``                  | ```"Pick Me!" ?: "I won't be picked"``` | This is essentially the same as the previous one, except <VALUE_A> is evaluated rather than a separate condition. |
|  ``<VALUE_A> & <VALUE_B>``                  | ```1 & 0``` | This returns if the two values evaluate to be truthy (aka 1). This is logical AND, not binary AND, which E2 uses && for! |
|  ``<VALUE_A> \| <VALUE_B>``                  | ```1 \| 0``` | This returns if either of the two values evaluate to be truthy (aka 1). This is logical OR, not binary OR, which E2 uses \|\| for! |
|  ``!<VALUE>``                  | ```!0``` | This returns if the value DOES NOT evaluate to be truthy (aka 1). So 0 would evaluate to 1, and 1 to 0. Same as <VALUE> == 0 |
|  ``~<VALUE>``                  | ```~Button``` | **Must precede an @input variable** <br/><br/> Returns 1 if the current execution was caused by a change in the input variable. [See the E2 Triggers tutorial](https://github.com/wiremod/wire/wiki/E2:-Triggers)<br/></br> **USE THIS INSTEAD OF changed()** |
|  ``$<VALUE>``                  | ```$Button``` | **Must precede an @input or @output or @persist variable** <br/><br/> Returns the difference/delta of a variable between executions. [See the E2 Triggers tutorial](https://github.com/wiremod/wire/wiki/E2:-Triggers)<br/></br> **USE THIS INSTEAD OF changed()** |
|  ``-><VALUE>``                  | ```->Digiscreen``` | **Must precede an @input or @output variable** <br/><br/> If used on an input, returns 1 if it's wired to something. If used on an output, returns the number of wires to the output.<br/> **USE THIS INSTEAD OF changed()** |

## Advanced Syntax
|  Syntax                 | Example                               | Description                                                   |
| ----------------------- | ------------------------------------- | ------------------------------------------------------------- |
|  ``<TBL>[<INDEX>, <TYPE>]``                  | ``print(MyTable[1, string])`` or ``MyTable[1, string] = "Hello"``     | Get or Set the given index at a table-like object (array, table, gtable, etc). |
|  ``<TBL>[<INDEX>]``                  | ``print(XWL[1])`` or ``XWL[1] = rgb2digi(vec(), 3)``     | Get or Set the given index at a table-like object (array, table, gtable, etc). This one doesn't include the type, however is restricted only to numbers. |
|  ``switch (<CONDITION>) { ... }``                  | ``switch (1) { case 1, print("it's one") break default, print("Not one") }``     | This is essentially a large if () elseif () chain. You could use this to organize your code better. |
