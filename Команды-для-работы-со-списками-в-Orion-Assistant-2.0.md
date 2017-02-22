#Группа команд для работы со списками ассиста для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.AddType('typeName', ['typeValue'=targetRequest]);

Добавить тип или вызвать прицел добавления типа (если значени типа typeValue не указано).

***

- void Orion.RemoveType('typeName');

Удалить тип.

***

- void Orion.AddObject('objectName', ['objectValue'=targetRequest]);

Добавить объект или вызвать прицел добавления объекта (если значени объекта objectValue не указано).

***

- void Orion.RemoveObject('objectName');

Удалить объект.
