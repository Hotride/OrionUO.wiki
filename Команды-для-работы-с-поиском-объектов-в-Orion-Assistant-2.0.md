# Группа команд поисковых функций для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

flags - фильтры поиска:

- fast - поиск останавливается на первом найденном объекте;

- near - поиск ближайшего объекта к персонажу;

- mobile - поиск только живых существ;

- item - поиск только неодушевленных предметов;

- human - поиск только гуманоидных созданий, типы: 0x0190-0x0193, 0x03DB, 0x03DF и 0x03E2;

- live - поиск только живых существ;

- dead - поиск только мертвых существ, типы: 0x0192 и 0x0193.

- injured - поиск объекта с наименьшим количеством ХП (работает только для FindFriend/FindEnemy).

- next - поиск следующего объекта (работает только для FindFriend/FindEnemy).

- ignorefriends - игнорировать друзей (Introduced in OA 2.0.8.0).

- ignoreenemies - игнорировать врагов (Introduced in OA 2.0.8.0).

_При использовании human, live или dead - флаг mobile выставляется автоматически_

_При использовании next - флаг fast выставляется автоматически_

***

notoriety - Злобность искомого персонажа.

- innocent/blue (1)

- friendly/green (2)

- gray (3)

- criminal (4)

- enemy/orange (5)

- murderer/red (6)

- invulnerable/yellow (7)

***

distance - Дистанция поиска.

Помимо числовых значений может принимать строковые константы: finddistance, usedistance, opencorpsedistance.

***

# UseType
- bool Orion.UseType('graphic', ['color'=0xFFFF], ['container'=self], [recurse=true]);

Поиск объекта по типу и цвету в контейнере.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - recurse - Рекурсивный поиск по подконтейнерам.

(Introduced in OA 2.0.8.2) Результат: true в случае успешного использования.

***

# UseFromGround
- bool Orion.UseFromGround('graphic', ['color'=0xFFFF], ['distance'=useObjectsDistance], ['flags']);

Поиск объекта по типу и цвету на земле.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - distance - Дистанция поиска.

- - flags - Флаги фильтров поиска.

(Introduced in OA 2.0.8.2) Результат: true в случае успешного использования.

***

# UseTypeList
- bool Orion.UseTypeList('listName', ['container'=self], [recurse=true]);

Поиск объекта по списку поиска в контейнере.

- - listName - Имя списка поиска.

- - container - Контейнер, в котором производится поиск.

- - recurse - Рекурсивный поиск по подконтейнерам.

Результат: true если объект нашелся и был использован.

***

# UseFromGroundList
- bool Orion.UseFromGroundList('listName', ['distance'=useObjectsDistance], ['flags']);

Поиск объекта по списку поиска на земле.

- - listName - Имя списка поиска.

- - distance - Дистанция поиска.

- - flags - Флаги фильтров поиска.

Результат: true если объект нашелся и был использован.

***

# FindType
- StringList Orion.FindType('graphic', ['color'=0xFFFF], ['container'=backpack], ['flags'], ['distance'=searchObjectsDistance], ['notoriety'], [recurse]);

Поиск объекта по типу и цвету.

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - flags - Флаги фильтров поиска.

- - distance - Дистанция поиска.

- - notoriety - Злобность искомого персонажа.

- - recurse - Рекурсивный поиск по подконтейнерам.

Результат: Список найденных серийников.

***

# Ignore
- void Orion.Ignore('serial', [state=true]);

Установить/снять флаг игнорирования на объект serial.

***

# IgnoreReset
- void Orion.IgnoreReset();

Снять флаг игнорирования со всех объектов.

***

# FindObject
- GameObject Orion.FindObject('serial');

Результат: объект типа GameObject или null.

***

# Count
- int Orion.Count('graphic', ['color'=0xFFFF], ['container'=self], ['distance'=searchObjectsDistance], [recurse=true]);

Возвращает общее количество предметов (не количество найденных объектов, а количество предметов).

- - graphic - Тип или список типов для поиска. 0xFFFF игнорируется.

- - color - Цвет или список цветов для поиска. 0xFFFF игнорируется.

- - container - Контейнер, в котором производится поиск.

- - distance - Дистанция поиска.

- - recurse - Рекурсивный поиск по подконтейнерам.

Результат: количество предметов.

***

# ResetIgnoreList
- void Orion.ResetIgnoreList();

Сбросить использование списка игнорирования.

***

# UseIgnoreList
- void Orion.UseIgnoreList('listName');

Использовать список игнорирования listName.

***

# FindList
- StringList Orion.FindList('listName', ['container'=backpack], ['flags'], ['distance'=searchObjectsDistance], ['notoriety'], [recurse]);

Поиск объекта по списку поиска.

- - listName - Имя списка поиска.

- - container - Контейнер, в котором производится поиск.

- - flags - Флаги фильтров поиска.

- - distance - Дистанция поиска.

- - notoriety - Злобность искомого персонажа.

- - recurse - Рекурсивный поиск по подконтейнерам.

***

# ObjAtLayer
- GameObject Orion.ObjAtLayer('layerName', ['serial'=self]);

Результат: объект типа GameObject в указанном слое у объекта serial или null.

***

# FindFriend
- String Orion.FindFriend(['flags'=fast], ['distance'=searchObjectsDistance]);

Поиск объекта по списку друзей.

- - flags - Флаги фильтров поиска.

- - distance - Дистанция поиска.

***

# FindEnemy
- String Orion.FindEnemy(['flags'=fast], ['distance'=searchObjectsDistance]);

Поиск объекта по списку врагов.

- - flags - Флаги фильтров поиска.

- - distance - Дистанция поиска.

