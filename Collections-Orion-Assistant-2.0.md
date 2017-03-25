#A group of commands to work with lists in Orion Assistant 2.0

Command format:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.AddType('typeName', ['typeValue'=targetRequest]);

Add type or select type (if typeValue isn't suggested).

***

- void Orion.RemoveType('typeName');

Delete type.

***

- void Orion.AddObject('objectName', ['objectValue'=targetRequest]);

Add object or select object (if objectValue isn't suggested)

***

- void Orion.RemoveObject('objectName');

Delete object.

***

- void Orion.AddFindList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Add object properties or select to add object properties to Find list.

- - listName - list name. If not suggested - target selection appears to add properties to the currently selected element from the list(on the list tab), without auto-save.
- - graphic - object type.
- - color- object color.
- - comment - a comment, which will be displayed in the list.

***

- void Orion.ClearFindList('listName');

Delete search list with all it's content.

- - listName - list name.

***

- void Orion.AddIgnoreListObject(['listName'=targetRequest], ['serial'], ['comment']);

Add object to ignore list.

- - listName - list name.
- - serial - serial of the object..
- - comment - a comment, which will be displayed in the list.

***

- void Orion.AddIgnoreList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Add object properties or target selection appears to add object properties to the ignore list.

- - listName - list name. If not suggested - target selection appears to add properties to the currently selected element from the list(on the list tab), without auto-save
- - graphic - Тип объекта.
- - color- object color.
- - comment - a comment, which will be displayed in the list.

***

- void Orion.ClearIgnoreList('listName');

Delete search list with all it's content.

- - listName - list name.
