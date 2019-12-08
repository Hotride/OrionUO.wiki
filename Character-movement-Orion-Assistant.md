Command format:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - the return value of the function (void - the function returns nothing);

- NameSpace - the scope of the function;

- name - the name of the function;

- requiredParameters - required parameters;

- optionalParameters - optional parameters, the default value is indicated after the = sign

***

direction - string direction constants:

- 'North' / 'n' - direction 0

- 'NorthEast' / 'ne' - direction 1

- 'East' / 'e' - direction 2

- 'SouthEast' / 'se' - direction 3

- 'South' / 's' - direction 4

- 'SouthWest' / 'sw' - direction 5

- 'West' / 'w' - direction 6

- 'NorthWest' / 'nw' - direction 7

***

# void Orion.BlockMoving(state);

Blocks character movement.

***

# bool Orion.CanWalk(direction, x, y, z);

Check for the ability to take a step.

Result: true if you can step from the current coordinates (the turn is considered as a step).

***

# bool Orion.Step(direction, [run=false]);

Request to move a character with the ability to run.

Result: true if the step was successfully made (the turn is considered as a step).

***

# bool Orion.WalkTo(x, y, z, [distance=1]);

Path search to the specified coordinates until the specified distance is reached. Can be used within one screen.

Result: true if the destination or specified distance is reached.

***

# void Orion.StopWalking();

Cancel the path search.

***

# bool Orion.IsWalking();

Check: whether the character is currently moving (automatic movement).

Result: true if auto-movement is on.

***

# Introduced in 3.0.0.0

# void Orion.Turn('direction');

Trun player request.
