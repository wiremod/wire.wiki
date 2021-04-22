[[Jump to table of contents|#table-of-contents]]

# Weapon

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):weapon()

Returns the weapon that player E is currently holding (2 ops)

### ![Entity](Type-Entity.png "Entity") = ![Entity](Type-Entity.png "Entity"):weapon(![String](Type-String.png "String") Weaponclassname)

Returns the weapon with specified class of player E (2 ops)

### ![Array](Type-Array.png "Array") = ![Entity](Type-Entity.png "Entity"):weapons()

Returns the weapons that player E has (2 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):primaryAmmoType()

Returns the name of the primary weapon's ammo (2 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):secondaryAmmoType()

Returns the name of the secondary weapon's ammo (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):ammoCount(![String](Type-String.png "String") Ammo_type)

Returns the amount of stored ammo of type S on player E, excluding current clip (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):clip1()

Returns the amount of ammo in the primary clip of weapon E, -1 if there is no primary clip (2 ops)

### ![Number](Type-Number.png "Number") = ![Entity](Type-Entity.png "Entity"):clip2()

Returns the amount of ammo in the secondary clip of weapon E, -1 if there is no secondary clip 1) (2 ops)

### ![String](Type-String.png "String") = ![Entity](Type-Entity.png "Entity"):tool()

returns the name of the tool the player E is currently holding (2 ops)
