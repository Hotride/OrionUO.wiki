Command format:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - the return value of the function (void - the function returns nothing);

- NameSpace - the scope of the function;

- name - the name of the function;

- requiredParameters - required parameters;

- optionalParameters - optional parameters, the default value is indicated after the = sign

***

# String tile.Graphic();

Result: graphic of tile image.

***

# String tile.Color();

Result: tile color.

***

# int tile.X();

Result: X-axis coordinate.

***

# int tile.Y();

Result: Y-axis coordinate.

***

# int tile.Z();

Result: Z-axis coordinate.

***

# bool tile.Land();

Result: true if it is a terrain tile, false if it is static.

***

# int64 tile.Flags();

Result: Tile flags (temporarily not used, always 0).
