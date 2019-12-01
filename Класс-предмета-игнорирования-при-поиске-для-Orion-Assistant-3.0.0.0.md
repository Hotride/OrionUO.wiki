# Класс предмета игнорирования при поиске для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

- Создание нового предмета для поиска - new IgnoreListItem('graphic', [color='0xFFFF'], [serial=''], [comment=''])

Создать новый объект предмета для поиска с указанными параметрами

Результат: Новый объект типа IgnoreListItemObject.

***

# String ignoreItem.Graphic();

Результат: ИД картинки для игнорирования при поиске.

***

# String ignoreItem.Color();

Результат: Цвет для игнорирования при поиске.

***

# String ignoreItem.Serial();

Результат: Серийник предмета для игнорирования при поиске.

***

# String ignoreItem.Comment();

Результат: Комментарий к предмету.

***

- void ignoreItem.SetGraphic('value');

Изменить ИД картинки для игнорирования при поиске на value.

Если указано '0xFFFF' или 'any' - это поле игнорируется.

***

- void ignoreItem.SetColor('value');

Изменить цвет для игнорирования при поиске на value.

Если указано '0xFFFF' или 'any' - это поле игнорируется.

***

- void ignoreItem.SetSerial('value');

Изменить серийник предмета для игнорирования при поиске на value.

Если указано пустое поле или '0' - это поле игнорируется.

***

# void ignoreItem.SetComment('value');

Изменить комментарий к предмету на value.
