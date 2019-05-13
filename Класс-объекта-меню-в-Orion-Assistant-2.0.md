# Класс предмета меню для Orion Assistant 2.0.3.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# Serial
- String menu.Serial();

Результат: серийник меню.

***

# ID
- String menu.ID();

Результат: идентификатор меню.

***

# Name
- String menu.Name();

Результат: название меню.

***

# IsGrayMenu
- bool menu.IsGrayMenu();

Результат: серое меню (таблица) или обычное.

***

# Select
- void menu.Select(index);

Произвести выбор текущего меню по индексу элемента из этого меню.

***

# Select
- void menu.Select('name');

Произвести выбор текущего меню по имени предмета из этого меню.

***

# Close
- void menu.Close();

Закрыть текущее меню ничего не выбирая.

***

# ItemsCount
- int menu.ItemsCount();

Результат: количество предметов в меню.

***

# ItemID
- int menu.ItemID(index);

Результат: ID предмета меню под указанным индексом.

***

# ItemGraphic
- String menu.ItemGraphic(index);

Результат: Graphic предмета меню под указанным индексом.

***

# ItemColor
- String menu.ItemColor(index);

Результат: Color предмета меню под указанным индексом.

***

# ItemName
- String menu.ItemName(index);

Результат: Name предмета меню под указанным индексом.

