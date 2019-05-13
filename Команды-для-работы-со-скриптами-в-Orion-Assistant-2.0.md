# Группа команд управления состоянием скриптов для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# Wait
- void Orion.Wait('delay');

Ждать delay миллисекунд.

Помимо значения может принимать в параметр строковые константы: moveitemdelay, waittargetdelay, useitemdelay, keepcorpsedelay.

***

# Now
- int Orion.Now();

Результат: текущее время в миллисекундах.

***

# LoadScript
- void Orion.LoadScript('filePath');

Загрузить файл скрипта.

***

# Exec
- void Orion.Exec('functionName', [oneScriptRunning=false], [argumentsList]);

Запустить функцию.

- - functionName - Имя запускаемой функции.

- - oneScriptRunning - Проверять наличие запущенного экземпляра функции с таким же названием и предотвращать повторное выполнение.

- - argumentsList - Список параметров функции.

***

# Terminate
- void Orion.Terminate('functionName', ['functionsSave']);

Завершить выполнение скрипта. Регистр названий функций важен!!!

- - functionName - Название функции для завершения. Завершает все функции с таким именем. Если указано 'all' - завершает все функции, кроме указанных в functionsSave.

- - functionsSave - Функции, которые не нужно завершать, указываются через '|' например Orion.Terminate('all', 'Heal|Loot|CheckMana') - завершит все работающие фукнции, кроме Heal, Loot, CheckMana.

***

# ScriptRunning
- bool Orion.ScriptRunning('functionName');

Проверка, запущен ли скрипт.

Результат: true если скрипт запущен.

***

# Introduced in 2.0.7.0

# Launch
- void Orion.Launch('filePath', [arguments]);

Запуск сторонней программы по пути filePath с параметрами arguments.

***

# Contains
- bool Orion.Contains(text, pattern, [ignoreCase=true]);

Проверка на наличие в строке текста, или наборов текста, разделенных |

Работает аналогично поиску текста в журнале.

- - text - Текст для проверки.

- - pattern - Текст (или наборы текста) для поиска.

- - ignoreCase - true - игнорировать регистр, false - точное совпадение.

Результат: true если что-то нашлось.

***

# Split
- StringList Orion.Split(text, [separator=' '], [skipEmptyWorld=true]);

Разбиение строки text на слова, используя разделитель между словами separator.

- - text - Текст.

- - separator - Разделитель между словами.

- - skipEmptyWorld - true - пропускать пустые слова, false - добавлять их в массив.

Результат: Массив слов.

***

# Introduced in 2.0.8.0

# OAVersion
- String Orion.OAVersion();

Результат: Текущая версия ассистента, например "2.0.8.0".

***

# Connected
- bool Orion.Connected();

Результат: true если подключены к серверу и вошли в мир.

***

# Time
- String Orion.Time(['format'=hh:mm:ss.zzz]);

Результат: Возвращает текущее время, например "13:27:41.508".

***

# Date
- String Orion.Date(['format'=dd.MM.yyyy]);

Результат: Возвращает текущую дату, например "26.05.2017".

***

# Random
- int Orion.Random([value=2147483647]);

Результат: Возвращает случайное число от 0 до value-1.

***

# Random
- int Orion.Random(minValue, maxValue);

Результат: Возвращает случайное число от minValue до maxValue-1.

***

# Introduced in 2.0.15.0

# ActivateClient
- void Orion.ActivateClient();

Активировать окно клиента.

***

# ShutdownWindows
- void Orion.ShutdownWindows(['mode']);

Выключить компьютер. Если указан mode как 'forced' - добавляет соответствующий флаг.

***

# OnOffHotkeys
- bool Orion.OnOffHotkeys();

Получить текущее состояние использования хоткеев (включено/выключено)

Результат: true если хоткеи включены.

***

# OnOffHotkeys
- void Orion.OnOffHotkeys(state);

Изменить текущее состояние использования хоткеев (включено/выключено) на state.

***

# Introduced in 3.0.0.0

# PauseScript
- void Orion.PauseScript();

Поставить текущий скрипт на паузу.

***

# PauseScript
- void Orion.PauseScript('name');

Поставить указанный (name) скрипт на паузу.

***

# ResumeScript
- void Orion.ResumeScript('name');

Возобновить работу указанного (name) скрипта.

