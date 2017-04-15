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

***

- void Orion.AddFindList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Добавить свойства объекта или вызвать прицел добавления свойств объекта в список поиска.

- - listName - Имя списка. Если не указано - вызывает таргет для добавления свойств в текущий выбранный элемент списка (на вкладке списков), без автоматического сохранения.

- - graphic - Тип объекта.

- - color- Цвет объекта.

- - comment - Комментарий, который будет отображаться в списке.

***

- void Orion.ClearFindList('listName');

Удалить список поиска со всем его содержимым.

- - listName - Имя списка.

***

- void Orion.AddIgnoreListObject(['listName'=targetRequest], ['serial'], ['comment']);

Добавить объект в список игнорирования.

- - listName - Имя списка.

- - serial - Серийник объекта..

- - comment - Комментарий, который будет отображаться в списке.

***

- void Orion.AddIgnoreList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Добавить свойства объекта или вызвать прицел добавления свойств объекта в список игнорирования.

- - listName - Имя списка. Если не указано - вызывает таргет для добавления свойств в текущий выбранный элемент списка (на вкладке списков), без автоматического сохранения.

- - graphic - Тип объекта.

- - color- Цвет объекта.

- - comment - Комментарий, который будет отображаться в списке.

***

- void Orion.ClearIgnoreList('listName');

Удалить список поиска со всем его содержимым.

- - listName - Имя списка.

***

- StringList Orion.GetFriendList();

Получить список серийников друзей.

***

- StringList Orion.GetEnemyList();

Получить список серийников врагов.
