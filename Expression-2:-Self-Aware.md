# Expression 2: Self-Aware Functions  

With entity() you can use Entity-Support to get all the data from the expression-entity. With concmd() you can execute console commands.

Also, the chip has the ability to force itself. Forces aren't dispersed over a certain amount of time, all forces applied to an object within a tick are added up and then applied to the object. Force commands are best used with runOnTick(N) because you won't end up applying more than 1 force per tick and it is easier to do things like defy gravity.

| Function       | Returns                             | Description                                                 |
| -------------- |:-----------------------------------:| ----------------------------------------------------------- |
| entity()        | ![Entity](Type-Entity.png "Number") | Gets the entity of the expression            |
| concmd(S)        | ![Number](Type-Number.png "Number") | Takes a string and executes it in console. Returns 1 if it succeeded and 0 if it failed.The client must enable this in the console with "wire_expression2_concmd 1". "wire_expression2_concmd_whitelist" allows you to choose which commands can be used. |
| applyForce(V)        | None | Applies force according to the vector given (Forces independently on each axis unlike a vector thruster) |
| applyOffsetForce(V,V)        | None | Applies force to the expression according to the first vector from the location of the second                  |
| applyAngForce(V)        | None | Applies torque to the expression according to the given local angle|
| applyTorque(A)        | None | Applies torque to the expression according to the given local vector, representing the torque axis, magnitude and direction |
| selfDestruct()        | None | Removes the expression              |
| selfDestructAll()        | None | Removes the expression and all constrained props                  |
| ioOutputEntities(S)       | ![Array](Type-Array.png "Number") | Returns an array of all entities wired to the output S.              |
| ioInputEntity(S)        | ![Entity](Type-Entity.png "Number") | Returns the entity the input S is wired to.  |
| ioSetOutput(S, *)        | None | Trigger the output S of the E2 with the value *. |
| ioGetInput*(S)        | **\*** | Get the value of the input S of the E2.      |
| E:getName()        | ![String](Type-String.png "Number") | Returns the name of the E2 E.          |
| setName(S)       | None | Returns 1 if the expression was duplicated                  |
| changed(*)       | None | Checks if the value or variable was changed. Accepts any type except table and array.It detects changes by checking whether it was called with a different parameter at the same point in the last execution. Multiple calls to changed() in the _same_ execution are independent of each other.Note: Put changed(*) first in an IF AND statement or keep it out of conditional statements all together as changed(*) will silently fail if it was not called the previous execution. |
| select(N,*,...)  | * | Returns the Nth value given after the index, *'s zero element otherwise. If you mix types, the behaviour is undefined.  |
| hash()        | ![Number](Type-Number.png "Number") | Returns a numerical hash using the code of the E2 itself (Including comments). |
| hash(S)        | ![Number](Type-Number.png "Number") | Returns a numerical hash using the string specified. |
| hashNoComments()        | ![Number](Type-Number.png "Number") | Returns a numerical hash using the code of the E2 itself (Excluding comments).         |



