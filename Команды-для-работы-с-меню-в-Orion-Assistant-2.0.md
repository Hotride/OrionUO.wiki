#Группа команд для работы с меню для Orion Assistant 2.0.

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
