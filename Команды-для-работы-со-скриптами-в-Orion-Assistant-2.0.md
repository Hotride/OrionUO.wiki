#Группа команд управления состоянием скриптов для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.Wait('delay');

Ждать delay миллисекунд.

Помимо значения может принимать в параметр строковые константы: moveitemdelay, waittargetdelay, useitemdelay, keepcorpsedelay.

***

- int Orion.Now();

Результат: текущее время в миллисекундах.

***

- void Orion.LoadScript('filePath');

Загрузить файл скрипта.

***

- void Orion.Exec('functionName', [oneScriptRunning=false]);

Запустить функцию с возможностью одиночного запуска (если уже есть рабочая функция с таким же названием - не запустится повторно).

***

- void Orion.Terminate('functionName');

Завершить выполнение всех скриптов с названием scriptName.

***

- bool Orion.ScriptRunning('functionName');

Проверка, запущен ли скрипт.

Результат: true если скрипт запущен.
