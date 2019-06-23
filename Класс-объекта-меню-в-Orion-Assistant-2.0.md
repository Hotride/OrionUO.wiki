# Класс предмета меню для Orion Assistant 2.0.3.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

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

