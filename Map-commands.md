Command format:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - the return value of the function (void - the function returns nothing);

- NameSpace - the scope of the function;

- name - the name of the function;

- requiredParameters - required parameters;

- optionalParameters - optional parameters, the default value is indicated after the = sign

***

# void Orion.OpenOrionMap([x, y]);

Opens Orion map.

If x and y were defined, moves map window to given screen coordinates.

***

# void Orion.MoveOrionMap(x, y);

Moves map to given screen coordinates.

***

# void Orion.CloseOrionMap();

Close Orion map.

***

# void Orion.OpenEnhancedMap(['filePath']);

Opens Enchanced Map at 'filePath' (for example "D:\Games\UO\EnhancedMap.exe").

If 'filePath' wasn't defined, tries to open from a default location <UORoot>/Map/EnhancedMap.exe'
