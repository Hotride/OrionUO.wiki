# Класс объекта тайла для Orion Assistant 3.0.0.0.

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***

# String tile.Graphic();

Результат: ИД картинки тайла.

***

# String tile.Color();

Результат: Цвет тайла.

***

# int tile.X();

Результат: Координата по оси X.

***

# int tile.Y();

Результат: Координата по оси Y.

***

# int tile.Z();

Результат: Координата по оси Z.

***

- bool tile.Land();

Результат: true если это тайл ландшафта, false если статика.

***

# int64 tile.Flags();

Результат: Флаги тайла (временно не используется, всегда 0).
