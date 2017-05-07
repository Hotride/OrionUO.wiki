# Группа команд для работы с меню для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.InfoMenu();

Вывести в журнал информацию о контенте последнего пришедшего меню от сервера.

***

- void Orion.WaitMenu('prompt', 'choice');

Ожидание меню с заголовком prompt для выбора в нем объекта choice.

***

- void Orion.CancelWaitMenu();

Отмена ожидания меню.

***

- int Orion.MenuCount();

Информация о количестве открытых меню.

Результат: количество открытых меню.

***

- MenuObject Orion.GetMenu('nameOrIndex');

Получить объект меню по имени или по индексу.

Результат: объект типа MenuObject или null, если меню с указанным именем или индексом не существует.

***

- void Orion.SelectMenu('name', 'itemName');

Произвести выбор в открытом в клиенте меню name предмета с именем itemName.

***

- void Orion.CloseMenu('name');

Закрыть открытое в клиенте меню name.
