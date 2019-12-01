# Класс свойства предмета поиска для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

- Создание нового свойства - new FindItemProperty('name', [minValue=0], [maxValue=100])

Создать новый объект свойства предмета для поиска с указанными параметрами

Результат: Новый объект типа FindItemPropertyObject.

***

# String prop.Name();

Результат: Название свойства.

***

# int prop.MinValue();

Результат: Минимальное значение для поиска.

***

# int prop.MaxValue();

Результат: Максимальное значение для поиска.

***

# void prop.SetName('name');

Изменить название свойства на name.

***

# void prop.SetMinValue(value);

Изменить минимальное значение свойства на value.

***

# void prop.SetMaxValue(value);

Изменить максимальное значение свойства на value.
