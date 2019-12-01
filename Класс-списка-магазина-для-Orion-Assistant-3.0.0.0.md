# Класс списка магазина для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

# String shopList.Name();

Результат: Название списка магазина.

***

- ShopListItemObjectList shopList.Items();

Результат: Список предметов магазина, объекты типа ShopListItemObject.

***

# void shopList.SetName('value');

Изменить имя списка магазина на value.

***

- void shopList.SetItems(shopListItemObjectList);

Изменить список предметов магазина на shopListItemObjectList.
