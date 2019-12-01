# Класс списка поиска для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

# String findList.Name();

Результат: Название списка поиска.

***

- FindListItemObjectList findList.Items();

Результат: Список предметов для поиска, объекты типа FindListItemObject.

***

# void findList.SetName('value');

Изменить имя списка поиска на value.

***

- void findList.SetItems(findListItemObjectList);

Изменить список предметов для поиска на findListItemObjectList.
