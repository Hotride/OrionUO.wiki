#Группа команд поисковых функций для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.UseType('graphic', ['color'=0xFFFF], ['container'=self], [recurse=true]);

Поиск объекта по типу и цвету в контейнере.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - recurse - Рекурсивный поиск по подконтейнерам.

***

- void Orion.UseFromGround('graphic', ['color'=0xFFFF], ['distance'=useObjectsDistance], 'flags');

Поиск объекта по типу и цвету на земле.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - distance - Дистанция поиска. Помимо числовых значений может принимать строковые константы: finddistance, usedistance, opencorpsedistance.

- - flags - Флаги фильтров поиска: fast - поиск останавливается на первом найденном объекте, near - поиск ближайшего объекта к персонажу, mobile - поиск только живых существ, item - поиск только неодушевленных предметов.

***

- StringList Orion.FindType('graphic', ['color'=0xFFFF], ['container'=self], ['flags'], ['distance'=searchObjectsDistance], ['notoriety'], [recurse=true]);

Поиск объекта по типу и цвету.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - flags - Флаги фильтров поиска: fast - поиск останавливается на первом найденном объекте, near - поиск ближайшего объекта к персонажу, mobile - поиск только живых существ, item - поиск только неодушевленных предметов.

- - distance - Дистанция поиска. Помимо числовых значений может принимать строковые константы: finddistance, usedistance, opencorpsedistance.

- - notoriety - Злобность искомого персонажа. innocent/blue, friendly/green, gray, criminal, enemy/orange, murderer/red, invulnerable/yellow

- - recurse - Рекурсивный поиск по подконтейнерам.

Результат: Список найденных серийников.

***

- void Orion.Ignore('serial', [state=true]);

Установить/снять флаг игнорирования на объект serial.

***

- void Orion.IgnoreReset();

Снять флаг игнорирования со всех объектов.

***

- GameObject Orion.FindObject('serial');

Результат: объект типа GameObject или null.

***

- int Orion.Count('graphic', ['color'=0xFFFF], ['container'=self], ['distance'=searchObjectsDistance], [recurse]);

Возвращает общее количество предметов (не количество найденных объектов, а количество предметов).

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - distance - Дистанция поиска. Помимо числовых значений может принимать строковые константы: finddistance, usedistance, opencorpsedistance.

- - recurse - Рекурсивный поиск по подконтейнерам.

Результат: количество предметов.

***

- void Orion.ResetIgnoreList();

Сбросить использование списка игнорирования.

***

- void Orion.UseIgnoreList('listName');

Использовать список игнорирования listName.

***

- StringList Orion.FindList('listName', ['container'=self], ['flags'], ['distance'=searchObjectsDistance], ['notoriety'], [recurse=true]);

Поиск объекта по списку поиска.

- - listName - Имя списка поиска.

- - container - Контейнер, в котором производится поиск.

- - flags - Флаги фильтров поиска: fast - поиск останавливается на первом найденном объекте, near - поиск ближайшего объекта к персонажу, mobile - поиск только живых существ, item - поиск только неодушевленных предметов.

- - distance - Дистанция поиска. Помимо числовых значений может принимать строковые константы: finddistance, usedistance, opencorpsedistance.

- - notoriety - Злобность искомого персонажа. innocent/blue, friendly/green, gray, criminal, enemy/orange, murderer/red, invulnerable/yellow

- - recurse - Рекурсивный поиск по подконтейнерам.

***

- GameObject Orion.ObjAtLayer('layerName', ['serial'=self]);

Результат: объект типа GameObject в указанном слое у объекта serial или null.
