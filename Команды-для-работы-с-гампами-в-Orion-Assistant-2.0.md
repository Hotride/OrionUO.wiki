# Группа команд для работы с гампами для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.HelpGump();

Запрос меню помощи сервера.

***

# Introduced in 2.0.7.0

- void Orion.InfoGump([index=-1]);

Вывод информации о гампе под номером index. Если index равен -1 то выводится информация о последнем гампе.
