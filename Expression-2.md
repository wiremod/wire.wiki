This wiki has been created so that everyone with a github account can contribute to the documentation, so please do.  If what you are looking for isn't listed here, use [the subreddit](https://www.reddit.com/r/wiremod) or the [Discord server](https://discord.gg/H8UKY3Y).

## Learn E2
* [Syntax](Expression-2-Syntax) <-- Start here to learn E2's syntax, then read up on [the ``E2:`` tutorials](https://github.com/wiremod/wire/wiki/E2:-Learning-and-getting-help)
* [Directives](Expression-2-Directives) <-- Learn what directives like ``@strict``, ``@autoupdate``, ``@trigger`` and ``@persist`` do
* [Editor](Expression-2-Editor) <-- See editor shortcuts <!--& how to configure the editor-->

## Console Commands

| Command                                        | Description                                                                                                                                                        |
|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| wire_expression2_model <model>                 | Manually changes the expression's model                                                                                                                            |
| wire_expression2_reload                        | Reloads all E2 extensions, useful for debugging your own extensions. Keep in mind that client-side files will be taken from gmod's cache in multi-player mode.     |
| wire_expression2_debug 0/1                     | Toggles debug mode, which shows info that might be useful for the developers. You need to do "wire_expression2_reload" after changing for this to have any effect. |
| wire_expression2_extension_enable <extension>  | Enables the specified extension.                                                                                                                                   |
| wire_expression2_extension_disable <extension> | Disables the specified extension.                                                                                                                                  |
| wire_expression2_unlimited 0/1                 | Enables/disables performance limiting.                                                                                                                             |

Note: Most E2 addons do not register themselves as extensions and thus cannot be turned on or off with the above commands. A notable exception is the [[Prop-core]] extension, which is disabled by default.

Also, you must run wire_expression2_reload in order for enabling/disabling extensions to take effect.

## Datatypes
Expression2 uses several datatypes and to keep the wiki at a reasonable size we use a shorthand for those datatypes, here is a list of all the shorthands used and the datatype they represent.

| Shorthand                                      | Datatype                                |
|------------------------------------------------|-----------------------------------------|
| [[Type-Number.png]]                            | [Number](#Number)                       |
| [[Type-Vector2.png]]                           | [Vector2](#Vector2)                     |
| [[Type-Angle.png]]                             | [Angle](#Angle)                     |
| [[Type-String.png]]                            | [String](#String)                     |
| [[Type-Entity.png]]                            | [Entity](#Entity)                     |
| [[Type-Array.png]]                             | [Array](#Array) |
| [[Type-Table.png]]                             | [Table](#Table)  |
| [[Type-RangerData.png]]                        | [RangerData](#RangerData) |
| [[Type-Bone.png]]                              | [Bone](#Bone)  |
| [[Type-Matrix2.png]]                           | [Matrix2](#Matrix2)  |
| [[Type-WireLink.png]]                          | [WireLink](#WireLink)  |
| [[Type-ComplexNumber.png]]                     | [ComplexNumber](#ComplexNumber)  |
| [[Type-Quaternion.png]]                        | [Quaternion](#Quaternion)  |

<!--
## Credits
I would like to extend thanks to all of the following people who have made contributions to Expression 2 in one way or another, making it into what it is today.

'''Shandolum, ZeikJT, Jimlad, Beer, Magos Mechanicus, Gwahir, chinoto, pl0x, Turck3, Ph3wl, Hunter234564, Fishface60, GUN, Bobsymalone, TomyLobo, Tolyzor, Jeremydeath, I am McLovin, Fizyk, Divran, Nebual, Rusketh'''

And of course all you others out there who use it, provide constructive feedback or help others become familiar with it!

Thank you! // Syranide

''P.S. I'm sorry if I forgot to mention someone!''
-->

<!--

### Performance
Did some performance tests in Garry's Mod to see what it could churn out:

~3.000.000/s arithmetic operations (+-*/) on numbers, 2000 ops, 200 executions in 0.13s

~850.000/s arithmetic operations (+-*/) on vectors, 2000 ops, 100 executions in 0.23s

Although E2 can do a lot, it has quotas to prevent servers from lagging. If the amount of ops used in a tick exceeds the tickquota, then the expression shuts down. Every tick, the ops used minus the softquota is added to a counter, if that counter exceeds the hardquota, then the expression shuts down. If your expression is shutting down, then it is recommended you learn better coding practices, such as storing commonly used values in a variable.

-->
