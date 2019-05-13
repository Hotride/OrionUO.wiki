# Группа команд для работы со списками ассиста для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# AddType
- void Orion.AddType('typeName', ['typeValue'=targetRequest]);

Добавить тип или вызвать прицел добавления типа (если значение типа typeValue не указано).

***

# RemoveType
- void Orion.RemoveType('typeName');

Удалить тип.

***

# AddObject
- void Orion.AddObject('objectName', ['objectValue'=targetRequest]);

Добавить объект или вызвать прицел добавления объекта (если значение объекта objectValue не указано).

***

# RemoveObject
- void Orion.RemoveObject('objectName');

Удалить объект.

***

# AddFindList
- void Orion.AddFindList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Добавить свойства объекта или вызвать прицел добавления свойств объекта в список поиска.

- - listName - Имя списка. Если не указано - вызывает таргет для добавления свойств в текущий выбранный элемент списка (на вкладке списков), без автоматического сохранения.

- - graphic - Тип объекта.

- - color- Цвет объекта.

- - comment - Комментарий, который будет отображаться в списке.

***

# ClearFindList
- void Orion.ClearFindList('listName');

Удалить список поиска со всем его содержимым.

- - listName - Имя списка.

***

# AddIgnoreListObject
- void Orion.AddIgnoreListObject(['listName'=targetRequest], ['serial'], ['comment']);

Добавить объект в список игнорирования.

- - listName - Имя списка.

- - serial - Серийник объекта..

- - comment - Комментарий, который будет отображаться в списке.

***

# AddIgnoreList
- void Orion.AddIgnoreList(['listName'=targetRequest], ['graphic', 'color'], ['comment']);

Добавить свойства объекта или вызвать прицел добавления свойств объекта в список игнорирования.

- - listName - Имя списка. Если не указано - вызывает таргет для добавления свойств в текущий выбранный элемент списка (на вкладке списков), без автоматического сохранения.

- - graphic - Тип объекта.

- - color- Цвет объекта.

- - comment - Комментарий, который будет отображаться в списке.

***

# ClearIgnoreList
- void Orion.ClearIgnoreList('listName');

Удалить список поиска со всем его содержимым.

- - listName - Имя списка.

***

# GetFriendList
- StringList Orion.GetFriendList();

Получить список серийников друзей.

***

# GetEnemyList
- StringList Orion.GetEnemyList();

Получить список серийников врагов.

***

# AddFriend
- void Orion.AddFriend('friendName', ['serial'=targetRequest]);

Добавить друга или вызвать прицел добавления друга (если значение serial не указано).

***

# RemoveFriend
- void Orion.RemoveFriend('friendName');

Удалить друга.

***

# ClearFriendList
- void Orion.ClearFriendList();

Очистить список друзей.

***

# AddEnemy
- void Orion.AddEnemy('enemyName', ['serial'=targetRequest]);

Добавить врага или вызвать прицел добавления врага (если значение serial не указано).

***

# RemoveEnemy
- void Orion.RemoveEnemy('enemyName');

Удалить врага.

***

# ClearEnemyList
- void Orion.ClearEnemyList();

Очистить список врагов.

***

# SetGlobal
- void Orion.SetGlobal(name, value);

Установить значение глобальной переменной name значением value. Тип переменной - всегда строка.

***

# GetGlobal
- String Orion.GetGlobal(name);

Получить значение глобальной переменной name.

Результат: Значение глобальной переменной name или пустая строка.

***

# ClearGlobals
- void Orion.ClearGlobals();

Очистить список глобальных переменных.

***

# Introduced in 3.0.0.0

# FriendListToString
- String Orion.FriendListToString(separator='|');

Выгрузка списка друзей в виде строки с использованием разделителя между серийниками separator.

Результат: Строка, список серийников всех друзей (пример: '0x12345678|0x43526171|0xD163DEF0').

***

# EnemyListToString
- String Orion.EnemyListToString(separator='|');

Выгрузка списка врагов в виде строки с использованием разделителя между серийниками separator.

Результат: Строка, список серийников всех врагов (пример: '0x12345678|0x43526171|0xD163DEF0').

