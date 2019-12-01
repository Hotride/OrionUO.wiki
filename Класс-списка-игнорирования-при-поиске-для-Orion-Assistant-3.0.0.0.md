# Класс списка игнорирования при поиске для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

# String ignoreList.Name();

Результат: Название списка игнорирования при поиске.

***

- ШIgnoreListItemObjectList ignoreList.Items();

Результат: Список предметов для игнорирования при поиске, объекты типа IgnoreListItemObject.

***

# void ignoreList.SetName('value');

Изменить имя списка поиска на value.

***

- void ignoreList.SetItems(ignoreListItemObjectList);

Изменить список предметов для игнорирования при поиске на ignoreListItemObjectList.
