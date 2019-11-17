# Класс предмета меню для Orion Assistant 2.0.3.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

# String menu.Serial();

Результат: серийник меню.

***

# String menu.ID();

Результат: идентификатор меню.

***

# String menu.Name();

Результат: название меню.

***

# bool menu.IsGrayMenu();

Результат: серое меню (таблица) или обычное.

***

# void menu.Select(index);

Произвести выбор текущего меню по индексу элемента из этого меню.

***

# void menu.Select('name');

Произвести выбор текущего меню по имени предмета из этого меню.

***

# void menu.Close();

Закрыть текущее меню ничего не выбирая.

***

# int menu.ItemsCount();

Результат: количество предметов в меню.

***

# int menu.ItemID(index);

Результат: ID предмета меню под указанным индексом.

***

# String menu.ItemGraphic(index);

Результат: Graphic предмета меню под указанным индексом.

***

# String menu.ItemColor(index);

Результат: Color предмета меню под указанным индексом.

***

# String menu.ItemName(index);

Результат: Name предмета меню под указанным индексом.
