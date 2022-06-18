The syntax in the Expression 2 will take some time to get used to, but will give you a lot of power over your expressions. Remember there is not just one way to code something, you can accomplish the same task in several ways.

In Expression 2 conditionals, numbers are considered false if they equal 0. Otherwise, they are considered true.
Functions and methods which conceptually return "true" or "false" return 1 and 0 respectively.

## Base Syntax

|  Syntax                 | Example                               | Description                                                   |
| ----------------------- | ------------------------------------- | ------------------------------------------------------------- |
|  ``if (<CONDITION>) {<CODE>}``                  | ```if (1) { print("This will always run") }```     | If the condition inside the if() is true (aka 1), the code inside the {} will run. |
|  ``elseif (<OTHERCONDITION>) {<CODE2>}``                  | ```elseif (0) { print("This will never run") }``` | **Must be preceded by if () {} or elseif () {}** <br/><br/> If the condition inside the previous if condition was not equal to 1 (not true), check if the <OTHERCONDITION> is true, then run the <STMT> |
|  ``else {<CODE2>}``                  | ``` else { print("Nothing is true!!") }``` | **Must be preceded by if () {} or elseif () {}**<br/><br/> If none of the conditions evaluate to true (aka 1), run the code inside the 'else' block. |
|  ``<CONDITION> ? <VALUE_A> : <VALUE_B>``                  | ```1 ? "Pick me!" : "I won't be picked"``` | Evaluates the <CONDITION> and either returns <VALUE_A> if it was true, or <VALUE_B> otherwise. |
|  ``<VALUE_A> ?: <VALUE_B>``                  | ```"Pick Me!" ?: "I won't be picked"``` | This is essentially the same as the previous one, except <VALUE_A> is evaluated rather than a separate condition. |
|  ``<VALUE_A> & <VALUE_B>``                  | ```1 & 0``` | This returns if the two values evaluate to be truthy (aka 1). This is logical AND, not binary AND, which E2 uses && for! |
|  ``<VALUE_A> \| <VALUE_B>``                  | ```1 \| 0``` | This returns if either of the two values evaluate to be truthy (aka 1). This is logical OR, not binary OR, which E2 uses \|\| for! |
|  ``!<VALUE>``                  | ```!0``` | This returns if the value DOES NOT evaluate to be truthy (aka 1). So 0 would evaluate to 1, and 1 to 0. Same as <VALUE> == 0 |
|  ``~<VALUE>``                  | ```~Button``` | **Must precede an @input variable** <br/><br/> Returns 1 if the current execution was caused by a change in the input variable. [See the E2 Triggers tutorial](https://github.com/wiremod/wire/wiki/E2:-Triggers)<br/></br> **USE THIS INSTEAD OF changed()** |
|  ``$<VALUE>``                  | ```$Button``` | **Must precede an @input or @output or @persist variable** <br/><br/> Returns the difference/delta of a variable between executions. [See the E2 Triggers tutorial](https://github.com/wiremod/wire/wiki/E2:-Triggers)<br/></br> **USE THIS INSTEAD OF changed()** |
|  ``-><VALUE>``                  | ```->Digiscreen``` | **Must precede an @input or @output variable** <br/><br/> If used on an input, returns 1 if it's wired to something. If used on an output, returns the number of wires to the output. |


## Preprocessor
|  Syntax                 | Example                               | Description                                                   |
| ----------------------- | ------------------------------------- | ------------------------------------------------------------- |
|  ``#``                  | ``# This is a single line comment``     | Anything written after "#" on the same line will be treated as a comment (it will be ignored when the chip runs) |
|  ``#[<XYZ>]#``                  | ```#[This is a multiline comment !!!]#```     | Anything written inside the #[]# will be treated as a comment (it will be ignored when the chip runs) |
|  ``#ifdef <SIGNATURE>``                  | ```#ifdef entity:print(number) <CODE> #endif``` | **PREPROCESSOR**<br/><br/> Only compiles the code inside of this (until #endif) if the given function signature exists on the server. |
|  ``#ifndef <SIGNATURE>``                  | ```#ifndef entity:print(number) <CODE> #endif``` | **PREPROCESSOR**<br/><br/> Only compiles the code inside of this (until #endif) if the given function signature DOES NOT exist on the server. |
|  ``#else <SIGNATURE>``                  | ```#ifndef entity:print(number) <CODE> #endif``` | **PREPROCESSOR**<br/><br/> Only compiles the code inside of this (until #endif) if the above #ifdef or #ifndef did not evaluate to be true. |
|  ``#endif``                  | ```#ifndef entity:print(number) <CODE> #endif``` | **PREPROCESSOR**<br/><br/> Marks the ending of the above #ifdef, #ifndef or #else blocks. |

## Advanced Syntax
|  Syntax                 | Example                               | Description                                                   |
| ----------------------- | ------------------------------------- | ------------------------------------------------------------- |
|  ``<TBL>[<INDEX>, <TYPE>]``                  | ``print(MyTable[1, string])`` or ``MyTable[1, string] = "Hello"``     | Get or Set the given index at a table-like object (array, table, gtable, etc). |
|  ``<TBL>[<INDEX>]``                  | ``print(XWL[1])`` or ``XWL[1] = rgb2digi(vec(), 3)``     | Get or Set the given index at a table-like object (array, table, gtable, etc). This one doesn't include the type, however is restricted only to numbers. |
|  ``switch (<CONDITION>) { ... }``                  | ``switch (1) { case 1, print("it's one") break default, print("Not one") }``     | This is essentially a large if () elseif () chain. You could use this to organize your code better. |
|  ``try {<CODE>} catch (<ERR>) {<ERRORCODE>}``                  | ``try { error("Hello") } catch (E) { print(E, "World!") }``     | This allows you to catch runtime errors either thrown by the error(s) function, or errors generated by the ``@strict`` directive. |

## Variables
In Expression 2, all variables must start with a capital letter. For instance:

```ts
variable = 5
```
__This will *not* work, as the "variable" does not begin with a capital letter.__
```ts
Variable = 5
```
__This, however, will work, as "Variable" begins with a capital letter.__

## Directives
To declare wiremod ``inputs``, ``outputs`` and ``persist``ent variables, you use directives.  
You can also use them to say the name of the E2, change the ``model``, tell it when to ``trigger`` and ``autoupdate`` and finally tell it to be a little more ``strict``.

```golo
@persist Variable:string
# Or
@persist [Variable SecondVariable]:string
```

```golo
@name Test
@inputs MyVar:array
@outputs TheirVar:vector
@persist Variable:number # Keep a variable across ticks
@autoupdate # Automatically update the E2 chip to your local copy in saves when you paste a dupe of it.
@strict # Raise more errors so you know why your E2 is acting strange.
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
function hello(Text: string, ) {
    print("Hello ", Text)
}
hello("World!")
```

### Meta-Functions
Prints hello with the name of the entity
The value from the <TYPE>: type is stored in a variable named "This".
```ts
function entity:hello() {
    print("Hello", This:name())
}
```

### Returns
You can return a value from your functions using the ``return`` keyword.  
Note you need to explicitly say the type the function will return (Note the "number" between "function" and the function name (multiply))
```ts
function number multiply(X, Y:number) {
   return X * Y
}
```