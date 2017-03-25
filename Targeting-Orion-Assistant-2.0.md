#A group of commands to work with targets for Orion Assistant 2.0.

Comand Format:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- bool Orion.HaveTarget();

Have a target.

Resul: true if target is on.

***

- void Orion.WaitTargetObject('serial');

Set the target trap for object(s) serial.

***

- void Orion.WaitTargetType('graphic', ['color'=0xFFFF], ['container'=self], ['flags'], [recurse=true]);

Set the target trap for object, found by searching container.

- - graphic - Type or type list for search. 0xFFFF ignored.

- - color - Colour or Colour list for search. 0xFFFF ignored.

- - container - Searched Container.

- - flags - Flag Search Filters.

- - recurse - Recursive Search in subcontainers.

***

- void Orion.WaitTargetGround('graphic', ['color'=0xFFFF], ['distance'=searchObjectsDistance], ['flags']);

Set the target trap for object found by search on the ground.

- - graphic - Type or type list for search. 0xFFFF ignored.

- - color - Colour or Colour list for search. 0xFFFF ignored.

- - distance - Search Distance.

- - flags - Flag Search Filters.

***

- void Orion.WaitTargetTypeList('findListName', ['container'=self], ['flags'], [recurse=true]);

Set the target trap for object, found by searching container.

- - findListName - Search list name.

- - container - Container being searched.

- - flags - Flag Search Filters.

- - recurse - Recursive Search in subcontainers.

***

- void Orion.WaitTargetGroundList('findListName', ['distance'=searchObjectsDistance], ['flags']);

Set the target trap for object found by searching the ground.

- - findListName - Search list name.

- - distance - Search Distance.

- - flags - Flag Search Filters.

***

- void Orion.WaitTargetTile('graphic', [x, y, z]);

Set the target trap on the ground.

graphic - type of the tile, might be lasttile

x - World X coordinate

y - World Y coordinate

z - World Z coordinate

***

- void Orion.WaitTargetTileRelative('graphic', [x, y, z]);

Set the target trap on the ground, against Character.

graphic - type of the tile, might be lasttile

x - X coordinate bias in the world

y - Y coordinate bias in the world

z - Z coordinate bias in the world

***

- void Orion.CancelWaitTarget();

Cancel of the current wait of the target.

***

- void Orion.TargetObject('serial');

Point the target on a serial object.

***

- void Orion.TargetType('graphic', ['color'=0xFFFF], ['container'=self], ['flags'], [recurse=true]);

Point the target on the object found by searching container.

- - graphic - Type or type list for search. 0xFFFF ignored.

- - color - Colour or Colour list for search. 0xFFFF ignored.

- - container - Searched Container.

- - flags - Flag Search Filters.

- - recurse - Recursive Search in subcontainers.

***

- void Orion.TargetGround('graphic', ['color'=0xFFFF], ['distance'=searchObjectsDistance], ['flags']);

Point the target on the object found by searching the ground.

- - graphic - Type or type list for search. 0xFFFF ignored.

- - color - Colour or Colour list for search. 0xFFFF ignored.

- - distance - Search Distance.

- - flags - Flag Search Filters.

***

- void Orion.TargetTypeList('findListName', ['container'=self], ['flags'], [recurse=true]);

Point the target on the object found by serching container.

- - findListName - Search list name.

- - container - Container being searched.

- - flags - Flag Search Filters.

- - recurse - Recursive Search in subcontainers.

***

- void Orion.TargetGroundList('findListName', ['distance'=searchObjectsDistance], ['flags']);

Point the target on the object found by searching the ground.

- - findListName - Search list name.

- - distance - Search Distance.

- - flags - Flag Search Filters.

***

- void Orion.TargetTile('graphic', [x, y, z]);

Point target on a ground.

graphic - type of the tile, might be lasttile

x - World X coordinate

y - World Y coordinate

z - World Z coordinate

***

- void Orion.TargetTileRelative('graphic', [x, y, z]);

Point target on a ground against Character.

graphic - type of the tile, might be lasttile

x - X coordinate bias in the world

y - Y coordinate bias in the world

z - Z coordinate bias in the world
